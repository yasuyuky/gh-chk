# GitHub CLI Extension - gh chk

This extension allows you to interact with various GitHub features, such as pull requests, issues, contributions, notifications, and track assignees, all within your command line.

## Installation

```
gh extension install yasuyuky/gh-chk
```

## Usage

```
gh chk [OPTIONS] <COMMAND>
```

## Commands

- `prs` - Show pull requests of the repository or user.
- `tui` - Interactive TUI for pull requests.
- `issues` - Show issues of the repository or user.
- `contributions` - Show contributions of the user.
- `notifications` - Show notifications of the user.
- `track-assignees` - Track assignees of the issues or pull requests.
- `search` - Search code.
- `login` - Login to GitHub.
- `logout` - Logout from GitHub.
- `help` - Print this message or the help of the given subcommand(s).

## Options

- `-f <FORMAT>` - Set output format. Default: `text`. Possible values: `text`, `json`.
- `-h, --help` - Print help.

For more usage information, you can run `gh-chk help <COMMAND>` to get details on how to use each command.

## Authentication

`gh-chk` reads tokens from `gh` auth (`~/.config/gh/hosts.yml` or `gh auth token`), falling back to `~/.config/gh-chk/config.toml`, then the `GITHUB_TOKEN` environment variable if needed.

## Examples

```
gh chk prs owner/repo
gh chk prs --merge owner/repo
gh chk -f json issues owner/repo
gh chk track-assignees owner/repo 10
gh chk search "language:rust repo:owner/repo"
```

## Merging pull requests

`gh chk prs --merge owner/repo` and the TUI's `m` key use GitHub's
[asynchronous merge API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request-asynchronously).
The TUI lets GitHub evaluate whether the selected PR can be merged or queued.
`prs --merge` retains the existing `CLEAN` state requirement and processes those
PRs sequentially in text mode; `-f json` continues to list PRs without merging them.

Merges follow the target branch's merge queue configuration and do not bypass
repository rules. For stacked PRs, GitHub also includes open downstack PRs.
The command polls every two seconds for up to 60 seconds after submission:

- `Merged PR` means the merge completed.
- `Added PR ... to the merge queue (not yet merged)` means queue admission completed.
- Failures report GitHub's reason. A polling timeout includes the request ID and
  status endpoint; the merge may still be running on GitHub.

### Local merge queue in the TUI

Press `m` on each PR in the order you want to merge them. The first starts
immediately. You can keep navigating and searching while the TUI polls GitHub.
The list shows `[merging]` and numbers the waiting PRs in submission order.
Press `u` on a waiting PR to remove it. Pressing `m` again does not resubmit
a waiting or active PR, or one marked `[merged]` or `[enqueued]`.

While a PR remains in the list, its last result appears as `[merged]`,
`[enqueued]` (accepted into GitHub's merge queue), or `[merge error]`.
Move the selection back to a PR with an error to see the reason again.

The TUI starts the next request when GitHub reports a merge, accepts the PR
into its own merge queue, or returns an error. It also moves on after a timeout.
Check GitHub before retrying an uncertain result. The TUI skips waiting PRs
that disappear from the open PR list on reload. Quitting discards the local
queue and leaves submitted requests running on GitHub.

## TUI

```
gh chk tui [<owner>[/<repo>]]
```

You can keep navigating, editing a search, or quitting while PRs, previews, and
contributions load, or while an approval is submitted. Requests are processed in
order; merging and automatic reloads run independently. Approval and repository
reload actions target the PR selected when you pressed the key, even if you move
to another PR while waiting. Search results from an earlier query are ignored
after you edit the query or leave search mode. If a preview fails to load, press
`r` to retry.

Basic keys:
- `q` - Quit.
- Arrow keys or `j`/`k` - Move selection.
- `Enter` or `o` - Open the selected pull request in browser.
- `p` - Open your GitHub profile in browser.
- `m` - Merge the selected PR or queue it behind the current merge.
- `u` - Remove the selected PR from the local waiting list.
- `s` - Search code. In the search input, use `Up`/`Down` to browse search history.
