# Contributing to OWASP DUSK

Sign off each commit under the [Developer Certificate of Origin](https://developercertificate.org/):

```sh
git commit --signoff -m "Describe your change"
```

Git adds a Signed-off-by trailer using your configured Git name and email. Read the DCO before signing off and only sign off on contributions you are entitled to submit.

Run `git log -1 --format=%B` to check the trailer before pushing. If your latest
unpublished commit is missing it, run `git commit --amend --signoff --no-edit`.

For suspected vulnerabilities, use the private reporting process in [SECURITY.md](SECURITY.md).
