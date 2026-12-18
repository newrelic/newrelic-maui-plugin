# Contributing

Contributions are always welcome. Before contributing please read the
[code of conduct](https://github.com/newrelic/.github/blob/main/CODE_OF_CONDUCT.md) and [search the issue tracker](issues); your issue may have already been discussed or fixed in `main`. To contribute,
[fork](https://help.github.com/articles/fork-a-repo/) this repository, commit your changes, and [send a Pull Request](https://help.github.com/articles/using-pull-requests/).

Note that our [code of conduct](https://github.com/newrelic/.github/blob/main/CODE_OF_CONDUCT.md) applies to all platforms and venues related to this project; please follow it in all your interactions with the project and its participants.

## Feature Requests

Feature requests should be submitted in the [Issue tracker](../../issues), with a description of the expected behavior & use case, where they’ll remain closed until sufficient interest, [e.g. :+1: reactions](https://help.github.com/articles/about-discussions-in-issues-and-pull-requests/), has been [shown by the community](../../issues?q=label%3A%22votes+needed%22+sort%3Areactions-%2B1-desc).
Before submitting an Issue, please search for similar ones in the
[closed issues](../../issues?q=is%3Aissue+is%3Aclosed+label%3Aenhancement).

## Pull Requests

1. Ensure any install or build dependencies are removed before the end of the layer when doing a build.
2. Increase the version numbers in any examples files and the README.md to the new version that this Pull Request would represent. The versioning scheme we use is [SemVer](http://semver.org/).
3. You may merge the Pull Request in once you have the sign-off of two other developers, or if you do not have permission to do that, you may request the second reviewer to merge it for you.

## Releasing

The **Release** workflow (`release.yml`) builds the packages and publishes them to nuget.org. Its `release` job runs in the `release` environment, so each run, dry runs included, waits for a second maintainer's approval.

The job gets its publish key through nuget.org [trusted publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing): the `NuGet/login` step exchanges the job's GitHub OIDC token for a short-lived key, which `scripts/release.sh` pushes with. nuget.org issues the key only to a run that matches this policy:

| Setting | Value |
| --- | --- |
| Package owner | `newrelic` |
| Repository | `newrelic/newrelic-maui-plugin` |
| Workflow | `release.yml` |
| Environment | `release` |
| Packages | `NewRelic.MAUI.Android.Binding`, `NewRelic.MAUI.iOS.Binding`, `NewRelic.MAUI.Plugin` |
| Scope | Push only new package versions |

A Mobile Agents maintainer's nuget.org account created the policy; sign in as that account and open **Trusted Publishing** to see or change it. The `NUGET_TRUSTED_PUBLISH_POLICY_USER` secret in the `release` environment holds the account's nuget.org username. nuget.org deactivates the policy if that account leaves the `newrelic` organization. To hand the policy over, create the same policy from another member's account, put that account's username in the secret, and delete the old policy.

- Renaming `release.yml` or the `release` environment needs the same change in the policy.
- The policy lists packages by ID because the `newrelic` organization also owns other teams' packages. A new package needs its ID added, and its first version needs a scope that allows new packages.

## Release notes

Release notes for the .NET MAUI agent are drafted automatically and reviewed by a person before they are published on docs.newrelic.com. The automation is shared with the other mobile agents and lives in [newrelic/newrelic-android-agent `.github/actions/release-notes/`](https://github.com/newrelic/newrelic-android-agent/tree/develop/.github/actions/release-notes); its README explains how each bullet is built.

**Every user-facing PR merged to `main` needs exactly one label:** `release-note:feature`, `release-note:enhancement` (including native agent version bumps), `release-note:bug` or `release-note:security`. The `Release notes - check` check comments on each PR with the bullet it will become. Put `[skip-docs]` in the description to leave a PR out.

1. On every merge to `main`, `release-notes-append.yml` adds the PR's bullet to the `net-maui-next` branch of `newrelic/docs-website`.
2. On every release, publishing the GitHub release runs `release-notes-generate.yml`, which reconciles those bullets, the PRs since the previous tag and the version's `CHANGELOG.md` entries, and opens a PR on `newrelic/docs-website`, ready for review (`readyForReview` in the settings). Its branch is on the bot's fork `newrelic-mobile-agents-bot/docs-website`, where collaborators can still edit the note. **Edit it before it merges**, and check its "PRs left out" list. To rebuild a note, run `release-notes-generate.yml` by hand with the version.
3. Settings are in `.github/release-notes.json`. The workflows need the `BOT_PAT` and `BOT_EMAIL` repository secrets.

Tag each release `X.Y.Z` (no `v`), after `CHANGELOG.md` has its `# X.Y.Z` entry: native agent updates reach the notes only through the CHANGELOG.

## Contributor License Agreement

Keep in mind that when you submit your Pull Request, you'll need to sign the CLA via the click-through using CLA-Assistant. If you'd like to execute our corporate CLA, or if you have any questions, please drop us an email at opensource@newrelic.com.

For more information about CLAs, please check out Alex Russell’s excellent post,
[“Why Do I Need to Sign This?”](https://infrequently.org/2008/06/why-do-i-need-to-sign-this/).

## Slack

We host a public Slack with a dedicated channel for contributors and maintainers of open source projects hosted by New Relic.  If you are contributing to this project, you're welcome to request access to the #oss-contributors channel in the newrelicusers.slack.com workspace.  To request access, please use this [link](https://join.slack.com/t/newrelicusers/shared_invite/zt-1ayj69rzm-~go~Eo1whIQGYnu3qi15ng).
