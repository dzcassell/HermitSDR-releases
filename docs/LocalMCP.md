# Local MCP for HermitSDR

HermitSDR exposes a local Model Context Protocol server through the installed
app executable. The client launches the helper over standard input and output.
The helper has no network listener and reads only the data explicitly shared
from the app.

Open **HermitSDR → Settings → AI & APIs → Local MCP** and choose **Copy Claude
Desktop Config**. In Claude Desktop, open **Settings → Developer → Edit Config**.
Add the copied HermitSDR entry to the existing `mcpServers` object and restart
the client. For Codex, install the Codex CLI, choose **Copy Codex Setup
Command** and run the copied command in Terminal. For GitHub Copilot CLI,
copy that same command and change its leading executable from `codex` to
`copilot` before running it. See [GitHub’s local MCP setup](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers).
For other stdio-capable clients, use the executable and arguments in the
copied JSON config. A client that requires an HTTP server needs a separate
transport configuration. Choosing OpenAI or Ollama as an Ask the Crab
backend does not configure an MCP client. For Ollama, the local client has to
support stdio MCP and use Ollama for inference.

| Tool | Share from HermitSDR | Expiry |
| --- | --- | --- |
| `get_receive_profile` | **Settings → AI & APIs → Local MCP → Share RX Snapshot** | 1 hour |
| `get_transmit_profile` | **Settings → AI & APIs → Local MCP → Share TX Snapshot** | 1 hour |
| `run_ssb_experiment` | **SSB Profile Lab → Share Take with Local MCP** | 20 minutes |
| `get_waterfall_case` | **Station → Performance → Mark Glitch**, then **Share Mark with Local MCP** | 1 hour |
| `get_receive_watch_summary` | **Radio → Scanning & Recording → Receive Watch → Share Summary with Local MCP** after stopping | 1 hour |

The transmit snapshot contains profile, source type, passband, EQ, dynamics,
effects and bypasses. Share a fresh snapshot after changing settings. Custom
names, callsign, logbook, credentials, device IDs and paths are excluded.

The receive snapshot contains mode, sample rate, filter, AGC, noise blankers
and reducers, EQ and CW DSP settings. It excludes the tuned frequency, station
identity, hardware identity and audio or IQ. Share it to ask a client to
explain an RX signal chain or propose a reversible listening comparison.

When the Signal History window has been opened this session and its history
holds readings from the last hour, the receive snapshot also carries
`signalHistory`, the chart's level series for the hour that ends at the
moment you share (`schemaVersion` is then 2; without it, 1):

| Field | Meaning |
| --- | --- |
| `unit` | Always `dBm`: every level below is the S-meter's calibrated reading in dBm. |
| `bucketSeconds` | Always 30: each point covers 30 seconds. |
| `startedAt`, `endedAt` | The hour covered, UTC (ISO 8601, whole seconds). |
| `points` | Oldest first, at most 120. A 30-second step with no readings has no point, so a gap is a time the history was not recording. |
| `points[].time` | Start of the step, UTC. |
| `points[].minDbm`, `meanDbm`, `maxDbm` | Lowest, mean (of the dB values) and highest reading in the step, to 0.1 dB. Absent when every reading in the step was left out. |
| `points[].floorDbm` | Mean in-filter noise floor estimate, dBm. Absent when unknown. |
| `points[].subMeanDbm` | Mean level of the SUB receiver, dBm. Absent while SUB was off. |
| `points[].samples` | Number of 20-per-second readings behind the figures. |
| `points[].excludedSamples` | Readings left out because the transmitter was keyed or the receiver was overloaded. Which of the two is not said. |

It is levels and times only. The frequency, band, mode, filter, antenna and
gain that Signal History records beside each reading, its automatic markers
and the notes you stamp are not shared, and nothing older than one hour is.
It is a copy taken when you press **Share RX Snapshot**; share again for a
newer hour. Untick **Include Signal History levels in the RX snapshot** to
share settings only. Independent receiver windows are not part of it (they
are not in the Signal History chart either).

A shared take is an explicit copy of up to eight seconds of voice in the local
account's application support directory. The tool accepts two to four draft
trials and returns metrics. It offers no file paths or audio playback to the
client. Use the Lab window to listen. Stopping the share removes the local
copy, and the app cleans up expired audio. Trials support a built-in SSB
profile, optional graphic or parametric EQ, and an optional single-band
compressor override. Use the Lab's **Audition Recipe** to play those settings
on your local take.

A waterfall case returns intervals around a marked glitch, with drawable
acquisition, busy Metal staging skips, spectrum rows, link sequence and
audio counter changes. The
receive watch summary carries detection counts and up to 20 peaks. It
excludes IQ, recording names and file paths. Sharing a summary does not start
or extend a watch.

Each source window can revoke its own share. **Settings → AI & APIs → Local MCP**
shows active shares with their expiry times and offers **Stop All Sharing**. Revocation
and expiry prevent further reads by the helper. A client may retain or send
data it previously received according to its own settings.

The server also offers prompt templates for SSB review, waterfall diagnosis,
replay scan interpretation and receive watch summaries. Ask for one proposed
adjustment and one way to compare it, with the evidence labeled. Tools can
analyze a copy or render an offline trial. HermitSDR has no MCP tool to apply
a setting, tune, arm or transmit.
