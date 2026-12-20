# manuscript-guard-skills

The skills of [manuscript-guard](https://github.com/BasileChretien/manuscript-guard) as a plugin without hooks, written for
Anthropic's plugin directory. manuscript-guard is a toolkit for writing a scientific
manuscript in which every number can be traced to its source. The skills work with its
Python package, which does the checking. Install the package first (`pip install
manuscript-guard`, or with `pipx` or `uv tool`): the skills tell the agent which of its
commands to run, and without it they do nothing.

Each release of manuscript-guard writes this repository from its own `plugin/skills`, so
nothing here is edited by hand. Report a problem, or propose a change, at
[manuscript-guard](https://github.com/BasileChretien/manuscript-guard/issues).

## Installing

From Anthropic's plugin directory, or from this repository, which is its own marketplace:

```bash
claude plugin marketplace add BasileChretien/manuscript-guard-skills
claude plugin install manuscript-guard-skills@manuscript-guard-skills
```

## The skills

One folder each under `skills/`. They take a paper project through its analysis plan,
drafting, results bound to the analysis, the literature, figures, a journal's requirements,
review panels, a co-author's check, the Word round trip and the answer to a journal's
reviewers. Start with `guide` and `project-setup`;
[the skills](https://github.com/BasileChretien/manuscript-guard/blob/main/docs/agent-tools.md#the-skills)
lists each one.

## Without hooks

The full plugin has five hooks besides these skills. They refuse an edit to a file the
toolkit writes itself, note the numbers just saved in a manuscript file, hold a command that
looks like a submission to the submission check, and say where the manuscript stands when a
session starts and after a turn that changed it. This edition has none of them, so nothing is
caught at the moment of the mistake. `check`, `build` and `submit` hold as they do
everywhere: an edited results file or an unbound number is reported when one of them next
runs. When a skill says what a hook does, that holds where the hooks run, and they do not
run here.

Nothing says when the skills and the package are from different releases, which the full
plugin's session-start hook says once. Update this plugin and upgrade the package together.

## The full plugin

manuscript-guard is its own plugin marketplace, from which the full plugin installs. Remove
this edition first: with both installed, every skill is there twice.

```bash
claude plugin uninstall manuscript-guard-skills
claude plugin marketplace add BasileChretien/manuscript-guard
claude plugin install manuscript-guard@manuscript-guard
```

[Agent tools](https://github.com/BasileChretien/manuscript-guard/blob/main/docs/agent-tools.md) says what the hooks do, and how Codex
and other agent tools install the skills.

## What sends data

No check calls a model. The checks ask the Zotero on the author's machine about the keys the
manuscript cites, where Zotero is running, and send nothing off the machine.

Once a day, the first command other than `doctor`, `init`, `serve` or a hook starts an update in
the background: it updates what is out of date and installs what the project lacks, through the
package managers and without asking, except what needs an administrator's rights.
`MANUSCRIPT_GUARD_NO_UPDATES=1` turns it off, and it never runs on a CI runner or with
`--offline`.

Other commands send data only when the author runs them, among them:

- `lookup`, `search`, `references --search` and `audit --lookup` ask public bibliographic
  services, such as Crossref, OpenAlex and PubMed, about the works cited.
- `fetch` and `style` download a reporting guideline's checklist or a citation style.
- `review --run --yes` sends the manuscript to the model providers the author lists in the
  project.
- `deposit --stage` and `--publish` send a bundle to Zenodo or OSF.
- `communicate publish --post` posts to Bluesky or Mastodon.
- A build with citations from Zotero asks the Zotero running on the author's own machine.

[The commands](https://github.com/BasileChretien/manuscript-guard/blob/main/docs/commands.md)
says what each command sends.

[PRIVACY.md](https://github.com/BasileChretien/manuscript-guard-skills/blob/main/PRIVACY.md) is the edition's privacy policy.

## Licence

MIT, as `LICENSE` says. Alpha: the skills and the package change with each release.
