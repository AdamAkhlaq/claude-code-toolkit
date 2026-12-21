# toolkit

A small Claude Code plugin with the skills I use across my projects.

## Install

```bash
claude plugin marketplace add AdamAkhlaq/claude-code-toolkit
claude plugin install toolkit@adamakhlaq
```

This makes the plugin available in every project on your machine. Start a new session to load it.

To get the latest version later:

```bash
claude plugin marketplace update adamakhlaq
claude plugin update toolkit@adamakhlaq
```

## Skills

| Skill | What it does |
| --- | --- |
| `/toolkit:yap` | Turns rough, dictated words into a clear prompt, asks about anything that would change the result, and runs it once you approve. |

## Develop

Try the plugin from a clone without installing it:

```bash
claude --plugin-dir .
```

After an edit, run `/reload-plugins` in the session. Before opening a pull request, check the plugin loads:

```bash
claude plugin validate .
```

Each skill is a folder in `skills/` with a `SKILL.md`. The plugin has no version number, so every commit on `main` is a new version.

## License

[MIT](LICENSE)
