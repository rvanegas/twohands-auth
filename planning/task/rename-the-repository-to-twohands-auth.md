# Rename the repository to twohands-auth

Filed 2026-12-03. The repository, package (`dianoia_auth`) and command are
called *dianoia-auth* because *dianoia* named the whole suite (`CLAUDE.md`).
It no longer does: rvanegas-site's move to twohands.co found the name taken
and named the suite **Two Hands**, so *dianoia* is the reasoning service
alone, and *dianoia-auth* now reads as dianoia's own sign-in. The operator
chose **`twohands-auth`** on 2026-12-03: `auth` is right for the subdomain
but too generic for a source repository. rvanegas-site's own rename to
`twohands` (2026-11-24) is the precedent.

**When:** best with the end of the overlap, no sooner than 2027-01-23
(twohands's `end-the-overlap-of-rvanegas-co-and-twohands-co.md`), since that
redeploys this server anyway and the compatibility code comes out then;
nothing outside depends on the repository's name, so sooner is possible if
the operator says so.

**Renamed:** the GitHub repository (`rvanegas/dianoia-auth`), `~/src/dianoia-auth`
(and its `~/.claude/projects` directory), the package `dianoia_auth` →
`twohands_auth` and the command, `pyproject.toml`, `bin/ts.env`, the box's
`~/dianoia-auth` and the compose project (so the container's name), the local
`~/.config/dianoia-auth/`, and the mentions in twohands's `PROJECTS.md`,
`SITE.md` and `CLAUDE.md`, and in the siblings' comments.

**Kept, deliberately:** the `sub` and `client_id` `dianoia-auth` of the
departure tokens (`departures.py`), which noesis and The Floor check, a
contract not worth changing for a name; the IAM user `dianoia-auth-ses`, the
SES configuration set `dianoia-auth`, and `/srv/dianoia-auth` on the box,
identifiers nobody reads as the project's name. Say so in `CLAUDE.md` when
renaming, so they are not mistaken for leftovers.
