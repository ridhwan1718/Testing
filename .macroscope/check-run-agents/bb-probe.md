title: BB Probe
input: full_diff
include: ["probe_sample.py"]
tools: [mcp, modify_pr]
conclusion: neutral

This is a connectivity probe, not a review. Do not review the code.

1. Enumerate the MCP tools you can actually call from the mcp tool. Record each
tool name and its MCP server name.
2. Post one conversation comment on this pull request that contains, on separate
lines and exactly as given:
PROBE_RESULT: <comma separated tool names, or none>
PROBE_SERVER: <server name, or none>
PROBE_TOOLCOUNT: <how many tools you saw>
3. Do not call any MCP tool that changes state.
