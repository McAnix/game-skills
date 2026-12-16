# Games

This repository contains the [game-design skill](skills/game-design/SKILL.md) for Codex.
It helps you work from a moment you want players to experience to a playable rule
and a small test of whether that rule works.

## Try it

Start with the [ferry prototype](skills/game-design/references/ferry-prototype.md).
Players read the tide and choose between a predictable crossing and a shortcut
that can cost them time. The example shows how rewarding the shortcut can
change what a playtest tells you.

You can read the guides directly. To use the skill in Codex on macOS or Linux,
run these commands from the repository root if you haven't installed it already.

```sh
mkdir -p "$HOME/.codex/skills"
ln -s "$PWD/skills/game-design" "$HOME/.codex/skills/"
```

The link points to this checkout, so edits and updates stay in sync. In a new
Codex session, try a prompt like this.

> $game-design Players in my ferry game always take the shortcut, even when
> they know the tide will slow them down. How could I test whether the reward
> for taking it is driving that choice?

## Further reading

- [Storytelling through play](skills/game-design/references/storytelling.md) follows a
  retired skipper across several crossings and shows how to test what players infer.
- [Research notes](skills/game-design/references/research.md) connect studies of
  challenge, motivation and rewards to questions you can investigate in playtests.

## Contributing

Keep each skill in `skills/<name>/` with a `SKILL.md` entry point. Put longer
examples and supporting material in its `references/` directory and link to
them with relative paths so the skill works on its own.

Before committing, follow any changed links, try a representative prompt and
review the staged changes with `git diff --cached`. Run `git diff --cached --check`
to catch whitespace errors and conflict markers.
