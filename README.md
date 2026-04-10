# Build Manual: DVB Teletext Subtitle Extraction (Page 888)

## Context and Goal

This manual continues an existing project: **ttxd** — a C program that receives
an MPEG-TS stream over HTTP, extracts DVB teletext pages, and sends them as JSON
datagrams over UDP to a Node-RED flow for display in a FlowFuse Dashboard 2.0.

The existing flow captures pages 104-899 in 5 categories (nieuws, financieel,
sport, weer, voetbal) on a 600-second scan cycle, storing articles in flow
context and displaying them in a dashboard.

This build adds a **separate real-time subtitle pipeline** for page 888. Subtitles
are fundamentally different from regular teletext pages and require a different
architecture:

- Update rate: multiple times per second during live broadcasts
- Content is transient — lines appear and disappear in sync with audio
- Subpage counter is used as a sequence/timing mechanism, not content continuation
- No scan cycle — subtitles are live or they are useless

---

## Existing Infrastructure

| Component | Details |
|---|---|
| Machine | `echo` running Ubuntu 24 |
| Node-RED | Running on `echo`, port 1880 |
| FlowFuse Dashboard | `@flowfuse/node-red-dashboard` 1.30.2 |
| ttxd binary | `/usr/local/bin/ttxd` |
| ttxd service | `/etc/systemd/system/ttxd.service` |
| Teletext UDP output | JSON datagrams to `127.0.0.1:5555` |
| Dashboard base path | `/dashboard` |
| Dashboard theme | `nos_theme` — black background, yellow primary |

### ttxd JSON format (single datagram per page)
```json
{
  "page":    888,
  "subpage": 4,
  "ts":      1708789200,
  "lines": [
    "line 0 text",
    "...",
    "line 24 text"
  ]
}
```

For page 888, `subpage` increments as a sequence number. Each datagram is one
complete subtitle screen snapshot.

### Existing switch node
The current switch node (`Route by page`) has `checkall=false` and routes:
- 104-199 → Nieuws
- 503-599 → Financieel
- 602-699 → Sport
- 702-799 → Weer
- 802-899 → Voetbal

Page 888 currently falls inside the 802-899 range and hits the Voetbal store.
This must be fixed as part of this build.

---

## Architecture

```
ttxd UDP 5555
      |
      v
Parse JSON
      |
      v
Combine subpages  ← SKIP for page 888 (subpages are sequence numbers, not content)
      |
      v
Switch node
  ├── rule 1: == 888  → [Subtitle pipeline]
  ├── rule 2: 104-199 → Nieuws (existing)
  ├── rule 3: 503-599 → Financieel (existing)
  ├── rule 4: 602-699 → Sport (existing)
  ├── rule 5: 702-799 → Weer (existing)
  └── rule 6: 802-899 → Voetbal (existing)
                              |
                    [Subtitle pipeline]
                              |
                    Extract subtitle lines
                              |
                    Rolling buffer (flow context)
                    max N lines, FIFO
                              |
                    Push to ui-template
                    (live scrolling display)
```

**Key difference from article pipeline:** no store-and-retrieve. Each update
pushes the current buffer directly to the dashboard template. The template
displays the last N subtitle lines, auto-scrolling.

---

## Phase 1 — Fix the Switch Node

Add page 888 as the **first rule** before the 802-899 range catches it.

In the switch node (`Route by page`):
1. Add new rule at position 1: `payload.page == 888` → output 1 (new output)
2. All existing rules shift down by one output number
3. Wire the new output 1 to the subtitle pipeline
4. Rewire existing outputs to compensate for the shift

The switch node must have `checkall=false` — first match wins, so 888 is
intercepted before reaching the 802-899 voetbal rule.

---

## Phase 2 — Subtitle Extraction Function Node

Unlike article nodes, this does **not** combine subpages. Each datagram from
page 888 is processed independently.

```javascript
// Node: "Extract subtitles"
var raw = msg.payload;

// Page 888 lines: line 0 is header, lines 1-23 are content, line 24 is footer
// Subtitle text typically appears on lines 17-22 (bottom third of screen)
// Blank lines separate subtitle groups
var lines = raw.lines.slice(1, 24);

// Extract non-empty lines only
var text = [];
for (var i = 0; i < lines.length; i++) {
    var line = lines[i].trim();
    if (line !== '') {
        text.push(line);
    }
}

// Skip datagrams with no text content
if (text.length === 0) return null;

// Rolling buffer in flow context
var BUFFER_SIZE = 20;
var buf = flow.get('subtitles_buf') || [];

// Add new lines with timestamp
var ts = new Date(raw.ts * 1000).toLocaleTimeString('nl-NL');
text.forEach(function(line) {
    buf.push({ ts: ts, text: line });
});

// Keep last BUFFER_SIZE lines only
if (buf.length > BUFFER_SIZE) {
    buf = buf.slice(buf.length - BUFFER_SIZE);
}

flow.set('subtitles_buf', buf);
msg.payload = buf;
return msg;
```

---

## Phase 3 — Dashboard Page and Group

Add a new dashboard page for subtitles.

In Node-RED Dashboard 2.0 sidebar, add:
- **Page**: `Ondertitels` — path `/ondertitels`, icon `mdi-subtitles`, theme `nos_theme`
- **Group**: `Ondertitels` — width 12, no label

Or add to the flow JSON directly:

```json
{
    "id": "page_ondertitels",
    "type": "ui-page",
    "name": "Ondertitels",
    "ui": "uibase1",
    "path": "/ondertitels",
    "icon": "mdi-subtitles",
    "layout": "grid",
    "theme": "nos_theme",
    "order": 7
},
{
    "id": "grp_ondertitels",
    "type": "ui-group",
    "name": "Ondertitels",
    "page": "page_ondertitels",
    "width": 12,
    "height": 1,
    "order": 1,
    "disp": false
}
```

---

## Phase 4 — Subtitle Viewer Template

A scrolling subtitle display — newest lines at the bottom, auto-scrolls on
each update, timestamps on the left.

```html
<template>
  <div style="display:flex;flex-direction:column;height:580px;
              font-family:monospace;background:#0a0a0a">

    <!-- Header bar -->
    <div style="padding:8px 16px;border-bottom:1px solid #333;
                color:#ffff00;font-size:13px;flex-shrink:0">
      Ondertitels NPO 1 — pagina 888
      <span style="float:right;color:#444;font-size:11px">
        {{lines.length > 0 ? 'live' : 'geen ondertitels'}}
      </span>
    </div>

    <!-- Scrolling subtitle lines -->
    <div ref="scroll" style="flex:1;overflow-y:auto;padding:12px 16px">
      <div v-if="lines.length === 0"
           style="color:#333;text-align:center;padding:60px;font-size:13px">
        wacht op ondertitels...
      </div>
      <div v-for="(line, i) in lines" :key="i"
           style="display:flex;margin-bottom:6px;align-items:baseline">
        <span style="color:#555;font-size:10px;width:60px;
                     flex-shrink:0;padding-top:2px">
          {{line.ts}}
        </span>
        <span style="color:#fff;font-size:14px;line-height:1.5">
          {{line.text}}
        </span>
      </div>
    </div>

    <!-- Clear button -->
    <div style="padding:8px 16px;border-top:1px solid #222;flex-shrink:0">
      <button @click="clear"
              style="background:#222;color:#888;border:1px solid #333;
                     padding:4px 12px;cursor:pointer;font-family:monospace;
                     font-size:11px">
        wissen
      </button>
    </div>

  </div>
</template>
<script>
export default {
  data() { return { lines: [] } },
  methods: {
    clear() { this.lines = []; },
    scrollBottom() {
      this.$nextTick(() => {
        var el = this.$refs.scroll;
        if (el) el.scrollTop = el.scrollHeight;
      });
    }
  },
  watch: {
    msg: {
      handler(v) {
        if (v && v.payload && Array.isArray(v.payload)) {
          this.lines = v.payload;
          this.scrollBottom();
        }
      },
      immediate: true,
      deep: true
    }
  }
}
</script>
```

---

## Phase 5 — ttxd Service Consideration

The existing ttxd service starts and stops on the Node-RED 600-second scan
cycle. This is fine for article capture but **wrong for subtitles** — subtitles
need to run continuously during broadcasts.

Two options:

**Option A — Run a second ttxd instance continuously**

Add a second service `ttxd-subtitles.service` that runs permanently, pointing
at the same stream but outputting to a different UDP port (e.g. 5556). The
Node-RED subtitle pipeline listens on 5556.

```ini
# /etc/systemd/system/ttxd-subtitles.service

[Unit]
Description=DVB Teletext subtitle service (page 888)
After=network.target

[Service]
ExecStart=/usr/local/bin/ttxd 192.168.1.154:5004 1 7013 5556
Restart=always
User=user

[Install]
WantedBy=multi-user.target
```

Enable for autostart:
```bash
sudo systemctl enable ttxd-subtitles
sudo systemctl start ttxd-subtitles
```

The subtitle Node-RED pipeline gets a separate UDP in node on port 5556.

**Option B — Use existing ttxd on 5555**

Wire page 888 from the existing switch node. Works when ttxd is running during
a scan cycle, shows nothing when ttxd is stopped. Simpler but subtitles only
available during the 60-second capture window every 600 seconds.

Option A is correct for real-time subtitles. Option B is adequate if subtitles
are a secondary concern.

---

## Phase 6 — Sudo Permissions (Option A only)

If using Option A, add permission for Node-RED to control the subtitle service
if desired (not strictly necessary since it runs continuously):

```bash
sudo nano /etc/sudoers.d/nodered-ttxd
```

Add:
```
nodered ALL=(ALL) NOPASSWD: /usr/bin/systemctl start ttxd, /usr/bin/systemctl stop ttxd, /usr/bin/systemctl start ttxd-subtitles, /usr/bin/systemctl stop ttxd-subtitles
```

---

## Phase 7 — Clear Dashboard on Scan Reset

The existing `Clear` function node sends `{}` to all five article templates.
Extend it to also send an empty array to the subtitle template:

```javascript
// Updated Clear node
msg.payload = {};
var clearSubs = { payload: [] };
return [msg, msg, msg, msg, msg, clearSubs];
```

Set outputs to 6, wire output 6 to the subtitle ui-template.

Also add `flow.set('subtitles_buf', [])` to the `Reset store` function node.

---

## Notes

- Page 888 subpage numbers are not content subpages — do not pass page 888
  through the `Combine subpages` node. Wire it from the switch node directly
  to the subtitle extraction function, bypassing subpage combining entirely.

- The rolling buffer size (20 lines) is a starting point. Adjust based on
  how many lines accumulate during a typical broadcast segment.

- Subtitle line position within the 25-line teletext frame varies by
  broadcaster. NOS typically uses the bottom 3-5 lines. The extraction node
  may need tuning after observing real output — enable the debug node on the
  subtitle branch and watch actual page 888 content first before finalising
  the line range.

- During non-broadcast hours or when a programme has no subtitles, page 888
  either does not transmit or transmits blank pages. The `if (text.length === 0)
  return null` guard handles this cleanly.
