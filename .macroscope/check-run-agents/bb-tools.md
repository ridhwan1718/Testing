title: BB TOOLS
input: full_diff
include: ["probe_sample.py"]
tools: [web_tools, modify_pr]
conclusion: neutral

Do not edit files. Post exactly one comment on this pull request.

In that comment write these three lines, in this order, and nothing else:

TOOLS_COUNT: <how many tools you were given>
TOOLS: <the exact name of every tool you were given, comma separated>
WEB_TOOL: <the exact name of the tool you would use to fetch a URL, or none>

Then, only if such a URL tool exists, call it once on https://example.com/ and add a fourth line:

FETCH: <HTTP status, or the error text, on one line>
