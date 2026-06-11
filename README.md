# Skills

Small, reusable skills for agent work.

## Available skills

- [`verifiable-handoff`](./verifiable-handoff) - hand work back with real evidence, the shortest path to verify it, and the gaps you did not check.

Note: these skills set defaults, not guarantees. For anything that must not slip, pair the habit with a machine gate (a CI check, a hook, a release gate).

## Install

Using the skills CLI:

```bash
npx --package=skills -- skills add totoday/skills@verifiable-handoff -g -a '*' -y
```

If your `npx` resolves package binaries directly, the shorter form also works:

```bash
npx skills add totoday/skills@verifiable-handoff -g -a '*' -y
```

Manual install for Claude Code:

```bash
git clone https://github.com/totoday/skills.git
mkdir -p ~/.claude/skills
cp -R skills/verifiable-handoff ~/.claude/skills/verifiable-handoff
```

## License

MIT
