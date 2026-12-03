# Rename the repository to twohands-auth

Filed 2026-12-03. *dianoia* stopped naming the suite when rvanegas-site's move
to twohands.co named it **Two Hands**, so *dianoia-auth* read as the reasoning
service's own sign-in. The operator chose **`twohands-auth`** on 2026-12-03
(`auth` alone is right for the subdomain but too generic for a source
repository). The package, command, compose service, deploy paths and passkey
user handle were renamed in this repository that day (`CLAUDE.md` names what
deliberately keeps the old name). What is left is outside it, each its own
verb, asked for separately:

- **The Mac:** `~/src/dianoia-auth` → `~/src/twohands-auth`, with its
  `~/.claude/projects` directory and `~/.config/dianoia-auth/` →
  `~/.config/twohands-auth/` (`ts env-pull` looks there by the directory's
  name).
- **twohands** (rvanegas-site): `PROJECTS.md` (the row, the section, the
  container `twohands-auth-twohands-auth-1`), `SITE.md`, `CLAUDE.md`, the
  `Caddyfile`'s comment; and the siblings' comments naming `dianoia-auth`.
