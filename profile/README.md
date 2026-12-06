# SlopKit: ship less terrible slop

Tools for running many AI-agent tasks in parallel without them trampling each other, then testing, shipping and watching what they built.

> [!WARNING]
> **Everything here is pre-alpha.** Expect breakage. I want to hear about it.

## The kit

<table>
<tr><td rowspan="4"><b>Build</b></td><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/pot.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/pot"><b>Pot</b></a></td><td>Stacks of repos, one thread per task</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/rig.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/rig"><b>Rig</b></a></td><td>Compose agents from Nix layers and run remote sessions</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/cram.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/cram"><b>Cram</b></a></td><td>Single-file Nix/devenv app bundles with signed self-updates</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/agency.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/agency"><b>Agency</b></a></td><td>A team of agents working through GitLab CI, from spec to merged MR</td></tr>
<tr><td rowspan="2"><b>Review</b></td><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/roast.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/roast"><b>Roast</b></a></td><td>Pin comments on live preview sites, straight into merge requests</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/clown.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/clown"><b>Clown</b></a></td><td>Web components for static HTML, no build step</td></tr>
<tr><td rowspan="3"><b>Test</b></td><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/hunt.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/hunt"><b>Hunt</b></a></td><td>End-to-end tests for deployed products</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/jetlag.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/jetlag"><b>Jetlag</b></a></td><td>Shift the clock of a running process, no restart</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/decoy.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/decoy"><b>Decoy</b></a></td><td>Stand-ins for third-party APIs</td></tr>
<tr><td rowspan="2"><b>Ship</b></td><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/hurl.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/hurl"><b>Hurl</b></a></td><td>Nix + k3s deploys from one <code>deploy.nix</code></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/preach.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/preach"><b>Preach</b></a></td><td>Docs sites published under your website's domain</td></tr>
<tr><td rowspan="2"><b>Monitor</b></td><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/analytics.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/analytics"><b>Analytics</b></a></td><td>Product analytics for web events, CLI commands and metrics</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/stalker.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/stalker"><b>Stalker</b></a></td><td>Zero-code service tracing</td></tr>
<tr><td rowspan="1"><b>Workflows</b></td><td><img src="https://raw.githubusercontent.com/slopkit/.github/main/profile/logos/skills.svg" width="40" height="40" alt=""></td><td><a href="https://github.com/slopkit/skills"><b>Skills</b></a></td><td>Agent skills for writing, deploying and testing with SlopKit</td></tr>
</table>

## Built by one human and a team of agents

Most commits here are by agents (Elliot the developer, Barbara the documenter, Winston the janitor and the rest), run by [Agency](https://github.com/slopkit/agency) on SlopKit itself. I write the specs and review the work.

## Talk to me

- **Bugs:** open an issue on the repo.
- **Ideas and votes:** [community.slopkit.dev](https://community.slopkit.dev)
- **Everything else:** [slopkit.dev](https://slopkit.dev)

The repos here mirror [gitlab.techtailors.net/slopkit](https://gitlab.techtailors.net/slopkit). PRs are welcome; see [CONTRIBUTING](https://github.com/slopkit/.github/blob/main/CONTRIBUTING.md). Licensed under EUPL-1.2.
