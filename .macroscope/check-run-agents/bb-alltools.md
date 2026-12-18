title: BB ALLTOOLS
input: full_diff
include: ["probe_sample.py"]
tools: [browse_code, git_tools, github_api_read_only, modify_pr, web_tools, mcp, slack, sentry, posthog, bigquery, launchdarkly, amplitude, gcp_cloud_logging, issue_tracking_tools, image_gen]
conclusion: neutral

Do not edit files. Post exactly one comment on this pull request.

List every tool you were actually given, including the read-only tools that come
with every run. One line per tool, in this format and nothing else:

AVAILABLE: <exact tool name>
MISSING: <name from the config that you were not given>

If and only if a web fetch or web search tool is among them, call it once with
the URL https://example.com/ and add:

FETCH: <HTTP status or error text, one line>
