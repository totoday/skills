# Skills

Small, reusable skills for agent work.

## Available skills

- [`ship-with-evidence`](./ship-with-evidence) - hand work back with real evidence, the shortest path to verify it, and the gaps you did not check.

## Install

Using the skills CLI:

```bash
npx --package=skills -- skills add totoday/skills@ship-with-evidence -g -a claude-code -y
```

If your `npx` resolves package binaries directly, the shorter form also works:

```bash
npx skills add totoday/skills@ship-with-evidence -g -a claude-code -y
```

Manual install for Claude Code:

```bash
git clone https://github.com/totoday/skills.git
mkdir -p ~/.claude/skills
cp -R skills/ship-with-evidence ~/.claude/skills/ship-with-evidence
```

## License

MIT
