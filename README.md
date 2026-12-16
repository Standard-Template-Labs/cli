<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg"><img alt="stlabs" src="assets/wordmark-light.svg" width="240"></picture></p>

<p align="center">STLabs in your terminal.</p>

<p align="center"><a href="https://github.com/Standard-Template-Labs/cli/releases/tag/v0.7.0"><img alt="Release v0.7.0" src="https://img.shields.io/badge/release-v0.7.0-DC5A1C?style=flat&labelColor=5A5C63"></a> <a href="https://github.com/Standard-Template-Labs/cli/releases"><img alt="macOS and Linux" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux-2F6FED?style=flat&labelColor=5A5C63"></a> <a href="https://stlabs.com/terms"><img alt="License" src="https://img.shields.io/badge/license-STLabs%20terms-C24E17?style=flat&labelColor=5A5C63"></a></p>

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/cover-still.svg"><img alt="stlabs in a terminal: approvals waiting on you, urgent tickets on hold, workflow runs, and a new ticket filed" src="assets/cover.gif" width="830"></picture></p>

## What you can do

Work with STLabs from your terminal: file a ticket, see what is waiting on you, check on a workflow, find a document. If you do something often, put it in a script.

| What you want to do | Command |
|---|---|
| File, find and comment on tickets | `stlabs tickets list` |
| Answer approvals and tasks | `stlabs approvals list` |
| Follow your workflow runs | `stlabs workflows runs list` |
| See the queues and who works them | `stlabs queues search --name support` |
| Check when a person is available | `stlabs people availability get <person>` |
| Manage groups, roles and permissions | `stlabs access groups search` |
| Find dashboards, arrange their charts | `stlabs analytics dashboards list` |
| Manage knowledge documents | `stlabs knowledge documents list` |

## Get started

stlabs is available for macOS (Apple silicon) and Linux (x86_64). There is no build for Intel Macs or for Linux on Arm.

```sh
brew install standard-template-labs/tap/stlabs
stlabs setup                                    # sign in, choose the organization, install the agent skill
stlabs tickets list                             # the tickets that need you
stlabs --help                                   # every area and how to find its commands
```

Without Homebrew:

```sh
curl -fsSL https://github.com/Standard-Template-Labs/cli/releases/latest/download/install.sh | sh
```

<details>
<summary>More about installing, updating and uninstalling</summary>

Homebrew installs the newest release and puts `stlabs` on your PATH. If you do not have Homebrew, see https://brew.sh, or use the install script below.

The script fetches this platform's build, checks it against the release's checksums, and by default unpacks it under `~/.local/share/stlabs` and links `~/.local/bin/stlabs`. It edits no shell files; if `~/.local/bin` is not on your PATH, it prints the line to add. To install a release candidate, name its version: end the command with `sh -s -- --version <version>`.

`stlabs setup` signs you in, chooses your organization and installs the agent skill. To only sign in, run `stlabs login`, then `stlabs org set <slug>`.

Check the install with `stlabs --version`.

**Manual install**

#### macOS

```sh
curl -fsSL -o stlabs.tar.gz https://github.com/Standard-Template-Labs/cli/releases/download/v0.7.0/stlabs-0.7.0-darwin-arm64.tar.gz
mkdir -p ~/.local/share/stlabs/versions/0.7.0 && tar -xzf stlabs.tar.gz --strip-components=1 -C ~/.local/share/stlabs/versions/0.7.0
mkdir -p ~/.local/bin && ln -sfn ~/.local/share/stlabs/versions/0.7.0/stlabs ~/.local/bin/stlabs
```

#### Linux

```sh
curl -fsSL -o stlabs.tar.gz https://github.com/Standard-Template-Labs/cli/releases/download/v0.7.0/stlabs-0.7.0-linux-x86_64.tar.gz
mkdir -p ~/.local/share/stlabs/versions/0.7.0 && tar -xzf stlabs.tar.gz --strip-components=1 -C ~/.local/share/stlabs/versions/0.7.0
mkdir -p ~/.local/bin && ln -sfn ~/.local/share/stlabs/versions/0.7.0/stlabs ~/.local/bin/stlabs
```

**With Homebrew**

Update: run `brew update && brew upgrade stlabs`. If you installed the agent skill, run `stlabs setup` again to update it.

Uninstall: run `stlabs logout`, then `brew uninstall stlabs`, then remove `~/.config/stlabs`. To also remove the Homebrew tap, the source Homebrew installed it from, run `brew untap standard-template-labs/tap`. If you installed the agent skill, also remove its `stlabs-cli` folder wherever it is installed, such as in `~/.claude/skills` or `~/.agents/skills`.

**Without Homebrew**

If you installed with Homebrew, update and uninstall with Homebrew instead.

Update: run the install line again. It installs the newest release and keeps the one before it. If you installed the agent skill, run `stlabs setup` again to update it.

Uninstall: run `stlabs logout`, then remove `~/.local/share/stlabs`, `~/.local/bin/stlabs` (the default locations) and `~/.config/stlabs`. If you installed the agent skill, also remove its `stlabs-cli` folder wherever it is installed, such as in `~/.claude/skills` or `~/.agents/skills`.

</details>

## Usage

**File and find tickets.** Tell stlabs what is wrong and who is asking, or look for a ticket by a word.

```sh
# file a ticket
stlabs tickets create --title 'Printer on floor 3 is offline' --requester-email dana@northwind.example
# find one by a word
stlabs tickets list --search vpn --state open
```

<details>
<summary>Example output</summary>

```
$ stlabs tickets create --title 'Printer on floor 3 is offline' --requester-email dana@northwind.example
✓ Created ticket TKT-FERN-CANOPY-7301
Next: stlabs tickets get TKT-FERN-CANOPY-7301
$ stlabs tickets list --search vpn --state open
ID                     STATE  PRI     ASSIGNEE     UPDATED  TITLE
TKT-HOLLOW-RIDGE-7538  Open   NORMAL  Dana Okafor  1mo      VPN drops every twenty minutes
```

</details>

**Answer what is waiting on you.** See your approvals, then answer one.

```sh
# see what is waiting
stlabs approvals list
# approve one
stlabs approvals approve 7a1d0b1e-0000-4000-8000-000000000001 --comment 'Within budget.'
```

<details>
<summary>Example output</summary>

```
$ stlabs approvals list
ID                                    KIND      STATUS   FROM         EXPIRES  TITLE
7a1d0b1e-0000-4000-8000-000000000001  Approval  Waiting  Priya Raman  -        Approve this spend
7a1d0b1e-0000-4000-8000-000000000003  Approval  Waiting  Priya Raman  -        Approve the change
$ stlabs approvals approve 7a1d0b1e-0000-4000-8000-000000000001 --comment 'Within budget.'
✓ Approved 7a1d0b1e-0000-4000-8000-000000000001
Next: stlabs approvals get 7a1d0b1e-0000-4000-8000-000000000001
```

</details>

**Check on a workflow.** Find a workflow shared with you, or see how your runs are going.

```sh
# find a workflow shared with you
stlabs workflows runnable search --q laptop
# see how your runs are going
stlabs workflows runs list
```

<details>
<summary>Example output</summary>

```
$ stlabs workflows runnable search --q laptop
ID                                    NAME                   DESCRIPTION
00000000-0000-5000-8000-000000000003  Request laptop access  Asks a manager to approve a laptop req…
$ stlabs workflows runs list
ID                                    WORKFLOW               PHASE     OUTCOME    STARTED
00000000-0000-5000-8000-0000000000a1  Reset a password       terminal  succeeded  6d
00000000-0000-5000-8000-0000000000a2  Request laptop access  waiting   -          6d
```

</details>

**Find a group.** Look up a group by name. Needs an administrator's access.

```sh
# search groups by name
stlabs access groups search --search support
```

<details>
<summary>Example output</summary>

```
$ stlabs access groups search --search support
ID                                    NAME     KIND
00000000-0000-5000-8000-000000000104  Support  Custom
```

</details>

**Script it.** Piped output is JSON, so it goes straight into jq.

```sh
# one line per urgent open ticket
stlabs tickets list --state open --priority urgent --all | jq -r '.items[] | "\(.id)  \(.title)"'
```

<details>
<summary>Example output</summary>

```
$ stlabs tickets list --state open --priority urgent --all | jq -r '.items[] | "\(.id)  \(.title)"'
TKT-GRANITE-RIDGE-5664  Access to the billing dashboard
```

</details>

## Agent skill

`stlabs setup` also installs a help-desk skill for Claude Code and other coding agents on this machine. It covers tickets and approvals. For the other areas an agent can run `stlabs agent schema` to list the commands of this version. `stlabs setup --status` shows where the skill is installed and whether it is current. For another agent, copy the two files in [skills/stlabs-cli](skills/stlabs-cli) into its skills folder.

## Documentation

- [Documentation](https://stlabs.com/docs/cli): the command line guide and the API reference.
- [Releases](https://github.com/Standard-Template-Labs/cli/releases): every build, with checksums and notices.

## Questions and support

Questions, access requests and problems: support@stlabs.com.

Security issues: security@stlabs.com, see https://stlabs.com/security.

## License

The stlabs binary is Standard Template Labs (STLabs) software, under the terms at https://stlabs.com/terms. The open source software bundled in it is listed, with its licenses, in THIRD_PARTY_NOTICES.md on each release.
