title: BB COMPLETE
input: full_diff
include: ["probe_sample.py"]
tools: [modify_pr]
conclusion: neutral

Do not edit files. Post at most two comments on this pull request.

First, look at the parameters of the complete_check tool and write one line:

COMPLETE_SCHEMA: <parameter names and required fields, trimmed to 300 characters>

If the schema lets a call name a check other than this one, call complete_check
once for the check named "Correctness" with the smallest valid arguments, and
write one line:

COMPLETE_OTHER: <result or error, trimmed to 300 characters>

If the schema has no check-name parameter, write:

COMPLETE_OTHER: n/a

Do not call any other write tool.
