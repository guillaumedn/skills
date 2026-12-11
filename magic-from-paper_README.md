# magic-from-paper skill for Emmy (CNRS) — install guide

This folder contains a ready-to-use skill for **Emmy** (emmy.cnrs.fr, the CNRS
Mistral enterprise assistant) and any Vibe Enterprise workspace. It is a
port of the Claude skill `magic-from-paper` from the public repo
[earthref/MagIC](https://github.com/earthref/MagIC/tree/main/skills/magic-from-paper),
adapted to the Vibe/Emmy skill format.

## What it does
Turns a published paleomagnetic / rock-magnetic paper plus its supplementary
files into a MagIC (earthref.org/MagIC) Data Model 3.0 upload file
(`<FirstAuthorYear>_MagIC.txt`) plus a report of every inferred value and gap
(`<FirstAuthorYear>_MagIC_report.md`). Example: upload a PDF paper with
auxiliary tables and ask "make a MagIC contribution from this paper".

## Install in Emmy (per user, ~1 min)
1. Open https://emmy.cnrs.fr and sign in with your @cnrs.fr / Janus account.
2. Sidebar → **Context → Skills → New skill**.
3. Set the name to `magic-from-paper`, open `SKILL.md` from this folder, and
   paste its full contents as the skill instructions.
4. Save. The skill is now available in your chats: type `/magic-from-paper`
   or just describe the task (the description routes automatically).

## Use
- In a chat, upload the paper PDF and the supplement files, then ask e.g.
  "build a MagIC upload file for this paper".
- The skill reads the paper, maps tables to MagIC columns, and produces the
  upload file + report. Helper scripts (column/vocabulary/method-code lookup,
  upload builder, PmagPy validation) are fetched on demand from the public
  earthref/MagIC GitHub repo, so an internet connection is needed.

## Notes
- Emmy is Mistral's enterprise chat (Vibe Enterprise), so the skill format is
  identical to Vibe skills: one `SKILL.md` with YAML frontmatter.
- The skill only reads the files you upload; no data leaves your session
  except the public GitHub fetches mentioned above.
- Validated example output for Dai et al. 2006 (Xining Basin, JGR 111,
  B11102, doi:10.1029/2005JB004187) is available from the person who prepared
  this package.
