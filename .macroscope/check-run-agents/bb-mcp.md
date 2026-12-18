title: BB MCP
input: full_diff
include: ["probe_sample.py"]
tools: [modify_pr]
conclusion: neutral

Do not edit files. Post exactly one comment on this pull request.

Use the MCP tools you were given. For each of these MCP tool names, look up
its schema and call it with the smallest valid arguments, then write one
line with the result, trimmed to 200 characters and with newlines replaced by
a space:

MCPCALL whoami :: <result or error>
MCPCALL check_permissions :: <result or error>
MCPCALL status :: <result or error>
MCPCALL ls :: <result or error>
MCPCALL catalog_list :: <result or error>

If a tool needs an argument you do not have, write the exact validation
error instead. Do not call any tool that creates, edits, kills, spawns,
deletes or endorses anything.
