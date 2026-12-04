# AI Use Disclosure — PA2

_Generative AI is allowed on PA2 as a tutor, reviewer, debugging partner and
helper with tooling. It is not allowed to be the author of your work. See the PA2
brief, "AI, Authorship and You". Fill in every section. "None" is an acceptable
answer only if it is true._

## 1. Did you use generative AI on this assignment?

- [ ] No. None of us used any generative AI tool for any part of PA2.
- [x] Yes, as described below.

## 2. Statement (the syllabus form)

> The author acknowledges the utilization of GitHub Copilot, accessed through
> Copilot SDK in VS Code, in the preparation of this assignment. It was used to
> debug the Python PA2 `make check` setup, identify the required Python import
> path, and edit the starter Makefile paths. No transport implementation or
> assignment test code was generated in these interactions.

## 3. Log

_One row per substantive interaction, by any team member. Summaries are fine; you do not need to paste
whole conversations, but keep them in case you are asked. This log records the
interactions visible in this chat; add any other AI use by team members or in
other chats/tools before submitting._

| # | Who | What was asked (summary) | What was used from the answer | What was changed or rejected | How it was checked |
|---|---|---|---|---|---|
| 1 | Oviya | Asked why `make check` could not open `etpt_selfcheck.py` at the configured home-directory path. | The diagnosis that the Makefile path did not match this checkout and should be relative to `starter/python`. | Set `PA2` to `../..` so the self-check and measurement scripts resolve under `project/pa2`; quoted script paths to support directories containing spaces. | Expanded the command with `make -n check`; the path resolved to `project/pa2/etpt_selfcheck.py`. |
| 2 | Oviya | Asked what Python path `make check` needed. | The self-check imports `etp_selfcheck` from the sibling `project/pa1` directory, so that directory must be on `PYTHONPATH`. | Added `$(PA2)/../pa1` to `PYTHONPATH`. | Ran `make check`; the prior `ModuleNotFoundError` was gone and the self-check started. |
| 3 | Oviya | Asked to update the Makefile to make the check run. | The path correction and Python import-path update. | Kept the self-check's nonzero exit status visible by removing `|| true`; quoted the measurement script path as well. | The self-check ran, but reported execution failures because `transport_etpt.py` raises `NotImplementedError`; this is separate from the path/import issue. |
| 4 | Oviya | Asked AI to list and format what I used AI for from the chat more succitnely. | I didn't change too much. | I checked it by making sure it matches all my prompts. |
| 5 | Oviya | Asked AI to give me an ordered list of things I need to do for the project plus finding the files that I need to work on. | I didn't really change or reject anything I just used it to understand the requirements for the project better. | This wasn't something I solely used to understand the project, but rather something to refer back as a quick list instead of perusing through the documents. |
| 6 | Madeline | Asked for help getting the `make check` and `make measure` to run | I used it's recommendation for finding the path that I needed to properly run those commands | I altered it's path from the generic instructions that it recommended to the specific path I needed | It was checked when I ran the command on the path and it worked properly |

## 4. Where AI-produced material remains

_List each file and function (or document section) that still contains code or
text an AI tool generated, even after you edited it._

- `project/pa2/starter/python/Makefile`: the `PA2` setting, the `check`
  command's `PYTHONPATH` and script path, and the quoted script path in
  `measure` were edited with AI assistance.
- `project/pa2/starter/python/AI_USE.md`: this disclosure and interaction log
  were drafted with AI assistance and should be reviewed for accuracy.

## 5. One thing the AI got wrong — or how you checked it

_Describe one answer, suggestion or piece of code that was wrong, misleading or
did not fit the specification, and how you caught it._

The first path correction fixed the location of `etpt_selfcheck.py` but did not include its sibling PA1 import dependency. Running `make check` exposed this as `ModuleNotFoundError: No module named 'etp_selfcheck'`. Adding `project/pa1` to `PYTHONPATH` fixed that import; a subsequent run reached the self-check tests. Those tests currently fail because the transport functions raise `NotImplementedError`, not because the self-check script or import path is missing.
