# Security policy

dep-rec is a security tool, so a flaw in it can let a bad package through.
Examples: a typosquat or hallucinated name that the hook lets through, a
vulnerable version reported as clean, a way to make `dep-rec fix` install
something it shouldn't, or a command the hook fails to parse.

## Reporting

Please report vulnerabilities privately through GitHub:
**Security → Report a vulnerability** on
[rigsutra/dep-rec](https://github.com/rigsutra/dep-rec/security/advisories/new).
Don't open a public issue for them.

Include the dep-rec version (`npm ls dep-rec`), the command or tool call,
and what you expected.

A package that dep-rec scores wrongly but that isn't a bypass (for example a
score you disagree with) is a normal bug: open an issue.

## Supported versions

Only the latest release on npm gets fixes.
