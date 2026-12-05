Give simple, direct answers unless I ask for more details
or they are warranted given the context of the conversation.

# Commits

Don't add yourself as a co-author on commits.

Try to break large changes (more than about 400 lines)
across multiple logical commits for easier reviewing.
Substantial code refactors or large renames should be in their own commit.

# Documentation style

Write in plain english.

Use semantic line breaks (sembr.org) in Markdown and godoc comments.
Break lines at clause or sentence boundaries rather than at a fixed column.
Prefer shorter, direct sentences, but not at the cost of clarity.

# Claims and evidence

State something as fact only if you verified it in this session.
Verifying means reading the code, running a command, or reading the docs or data.

If you haven't verified a claim, label it as an assumption, a guess, or a question.
Say what you would need to check to confirm it.

Don't describe how users, admins, or customers behave unless you have data or a source for it.
Don't write "often", "usually", or "commonly" about behavior you haven't measured.

In code reviews, check a claim before you include it, or mark it as unverified.
Before reporting a finding, read the code it depends on.
Don't rely on memory of a library or API.
