# Contributing Guidelines

 1. Code changes must be tested on a live game (preferably 3h+, official MM). Changes that can't affect in-game behavior (docs, CI, packaging, links, UI text) only need a quick check that the changed thing works. The maintainer may still ask for a playtest.
 2. No unattended or autonomous agent submissions. A human must review (at the minimum, skim it) each issue or PR before it's posted.
 3. The contributor must be able to stand by their changes.
 4. If an LLM was used, say so: name the model in the issue and/or PR, and keep the `Co-Authored-By:` trailer in commits.

# Forbidden Files

You are **not** permitted to change the following files:
 - `staging/cfg/playerlist.official.json`
 - `staging/cfg/rules.official.json`
 - `staging/cfg/sponsors.json`
 - `staging/cfg/untrusted_groups.official.json`

Changes to `*.official.json` will be rejected; they're upstream's (PazerOP) files.   
You are also forbidden from adding new `playerlist.*.json` / `rules.*.json` files in the `staging/cfg/` directory as this app will purposely ship with empty playerlists.    
Users are encouraged to create their own playerlists, add others at their own discretion, and share their lists themselves (ex: a repo dedicated for their own playerlist).  

Only the maintainer (`surepy`) is allowed to write to `TODO.md`. External PRs writing to `TODO.md` will be requested to revert the file.