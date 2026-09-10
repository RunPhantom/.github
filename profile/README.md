<div align="center">

# Run Phantom

### See the run. Find the reason.

**A local-first debugger for AI-agent runs.**

OpenTelemetry traces from your agents land in SQLite on your own machine. Spans, tool calls,
payloads, token counts and the whole conversation — readable, searchable, and still there
tomorrow morning.

</div>

---

## You were about to run it again

The agent did something wrong. You scroll back through stdout and there is nothing useful
there, because the run that produced the behaviour also destroyed the evidence of it.

So you run it again. Against a nondeterministic system. And hope it misbehaves the same way.

Run Phantom keeps the run. Open the span that failed, read the exact arguments it was called
with and the exact error it returned, and the answer is already on the screen.

---

## The trace outlives the store it lived in

Export a run to a file. Wipe the database. Import the file back.

The run returns with its spans, its streamed events and its conversation intact. No account,
no upload, no service to be down when you need it.

---

## What's here

| Repository | |
|---|---|
| **[Run-Phantom](https://github.com/RunPhantom/Run-Phantom)** | The daemon, browser UI, CLI and MCP server. MIT. |

---

<div align="center">
<sub>Nothing leaves the machine. No account, no telemetry, no API key required to read a trace.</sub>
</div>
