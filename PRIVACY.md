# Privacy

The privacy policy of manuscript-guard-skills, the skills of
[manuscript-guard](https://github.com/BasileChretien/manuscript-guard)
as a plugin without hooks. Its author runs no service for it: the plugin has no account, no
server and no telemetry. Nothing reaches its author unless a person posts it, as a report on
manuscript-guard's public issue tracker (see "Reports of a fault" below).

## What the plugin is

Instructions for an agent, and nothing that runs: no hooks, no MCP server and no script. The
skills tell the agent which commands of the manuscript-guard Python package to run on the
author's own project, and the agent runs them on the author's machine.

## What it reads and stores

A project is a folder on the author's machine, and the commands read and write its files
there. Some of these files hold personal data:

- `authors.yaml`: each author's name, degrees, email address, ORCID identifier,
  affiliations, contributions, funding and competing interests; who declared the use of AI;
  and the people named in roles such as the statistician, the data custodian and the ethics
  lead, who need not be authors, with their email address, ORCID identifier and
  organisation where given.
- The records of what people decided: the name or ORCID identifier of an author who approves
  the manuscript or signs off a finding, of a person whose review is recorded, and of a
  co-author whose answers or Word comments are brought back.
- The study's data, which may be about people, read where the author keeps them. The agent
  can read them like any other file unless the operating system keeps it out, through
  another account, a container or a volume that is not mounted: nothing in this plugin does.
  `manuscript-guard vault check` says whether the session it runs in can read them, and
  [the vault](https://github.com/BasileChretien/manuscript-guard/blob/main/docs/vault.md) describes each setup.

These files stay where the author keeps them. They leave the machine only as the author sends
them: in a built document, a submission, a repository the author pushes to, or through the
commands below.

Outside any project, the package keeps a record of each failure of its own, the newest
twenty, in a folder of the user's: the versions, the system's name, the command and the
names of its flags, the place in the code, and the error's message with paths, addresses,
secrets and authors' names taken out. Nothing is sent.
`MANUSCRIPT_GUARD_NO_REPORTS=1` records nothing.

The agent that follows the skills reads the project's files as it works, and what it reads
goes to the provider of its model, under that provider's terms. The plugin adds no other
recipient.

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

## Reports of a fault

After a failure of the tool's own, or a check that got something wrong, the skills have the
agent offer `manuscript-guard report-issue`. It writes a report from the failure's record, or
from a short made-up text that shows the fault, and gives the address of manuscript-guard's
GitHub issue page with the report filled in. It sends nothing itself. The person reads and
edits the report, and only their own click on Submit posts it, publicly, under GitHub's
terms. The skills tell the agent never to put the manuscript's own sentences in it unasked.

## How long data is kept

The plugin's author receives only what a person posts as an issue, which stays public on
GitHub until it is deleted. Each service a command sends data to keeps it under its own
policy.

## Questions

Ask at [manuscript-guard's issues](https://github.com/BasileChretien/manuscript-guard/issues).
For something that should not be public, use the private vulnerability reporting that
[SECURITY.md](https://github.com/BasileChretien/manuscript-guard/blob/main/SECURITY.md) describes.
