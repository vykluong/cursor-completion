# Zsh Completion for the Cursor CLI

[![CI](https://github.com/vykluong/cursor-completion/actions/workflows/ci.yml/badge.svg)](https://github.com/vykluong/cursor-completion/actions/workflows/ci.yml)

A [static](CONTRIBUTING.md#design-policy) Zsh completion script for the [Cursor CLI](https://cursor.com/docs/cli), for the `cursor-agent` command. It completes every visible and hidden command and option, with a few [deliberate exceptions](CONTRIBUTING.md#design-policy), plus the [feature-gated](CONTRIBUTING.md#scope-the-four-surface-tiers) `automations`, `cloud`, and `env` trees.

Generated against Cursor CLI 2026.10.16-e3cb207.

> **`cursor-agent` only.** The script no longer claims `agent`. On machines where `agent` is the Grok Build TUI, use Grok's own completion instead: run `grok completions zsh` and save the output as `_grok` in a directory on `fpath`. To cover both names, set its first line to `#compdef grok agent` and its final `compdef` line to `compdef _grok grok agent`.
>
> **Known limitation:** `tools/check-drift.zsh --static` does not yet mine Cursor CLI 2026.11.22. That build wraps the root program via `./src/root-program.ts` and moves the `worker` tree to `./src/commands/worker-cli.ts`, and the new `update --channel` option is not covered.

## Install

Download the script into a completions directory and add that directory to `fpath`:

```bash
mkdir -p ~/.zsh/completions
curl -fsSL -o ~/.zsh/completions/_cursor-agent \
  https://raw.githubusercontent.com/vykluong/cursor-completion/main/src/_cursor-agent

# in ~/.zshrc, BEFORE compinit:
fpath=(~/.zsh/completions $fpath)
autoload -U compinit && compinit
```

Alternatively, on Homebrew, drop the file into Homebrew's `site-functions` directory. It is already on `fpath` when you use Homebrew's zsh; with the macOS system zsh, add that directory to `fpath` before `compinit` as in the first block.

```bash
curl -fsSL -o "$(brew --prefix)/share/zsh/site-functions/_cursor-agent" \
  https://raw.githubusercontent.com/vykluong/cursor-completion/main/src/_cursor-agent
```

You can also clone the repository and copy `src/_cursor-agent` into either location.

## Try it

`cursor-agent <TAB>` (with a trailing space) lists every top-level command.

`cursor-agent mcp l<TAB>` narrows the list to what is valid there:

```
list
list-tools
login
```

`cursor-agent --mode <TAB>` completes the enum values:

```
ask
plan
```

`cursor-agent --model <TAB>` shows a hint instead of candidates, since models depend on your account:

```
model name (run cursor-agent --list-models to see them)
```

## Troubleshooting

If `cursor-agent <TAB>` completes nothing after installing, the cause is usually a stale completion cache:

```bash
rm -f ~/.zcompdump*
exec zsh
```

Completion binds to `cursor-agent` by command name, so a shell function of the same name does not break it. An `agent` shell function or binary is not completed by this script.

If you upgraded from a version whose header was `#compdef agent cursor-agent`, the completion cache still binds `agent` to this script, so Grok Build's `agent` gets Cursor's completions. Remove the cache and restart the shell:

```bash
rm -f ~/.zcompdump*
exec zsh
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the design policy, tests, tooling, and release process. Changes per CLI release are recorded in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).
