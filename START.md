# Start here

Work however you like. By hand, with an AI, in any editor, on any computer. Nobody has to use AI, Discord or a certain tool, and nobody minds if you do.

New to all of this? Take the first way. Know your way around git? Skip to the second.

## Am I in?

You get access to each project separately; there is nothing else to join. Sign in to GitHub and open the one you want to work on:

- [Kero Games](https://github.com/kero-lab/kero-games) and [KeroHub](https://github.com/kero-lab/kerohub): you see a list of files? You're in. You see a 404 page? Not yet: check that you're signed in with the right account, then [look for an open invite](https://github.com/kero-lab), or send Ara your GitHub name.
- [Kero UI](https://github.com/kero-lab/ui): open to everybody.

The Discord server is separate. It doesn't give you access to the code, and you don't need it to start.

## With an AI

You need an AI app that can run things on your computer, like Claude Code, Codex, Cursor or Gemini CLI. Paste this into it:

```text
Help me start with Kero Lab. Read https://raw.githubusercontent.com/kero-lab/.github/main/START.md and follow the part "For the AI". I'm new to this, so explain things in plain words.
```

It checks what you have, tells you what is missing and stops when it needs you. You don't need to know what any of the words mean.

## With git

It's a normal fork and pull request.

```bash
git clone git@github.com:<you>/kero-games.git
cd kero-games
git remote add upstream git@github.com:kero-lab/kero-games.git
bun run setup
bun dev
```

- **Access:** `kerohub` and `kero-games` are private. Ask Ara for an invite; GitHub wants two-factor sign-in for it. `ui` is public: no invite, no `setup`, just `bun install` and `bun run storybook`.
- **Tools:** Git, [Bun](https://bun.sh) and Node.js 22 or newer. Only `kerohub` also needs a token for our shared packages: `gh auth login --scopes read:packages`, or a classic token with only `read:packages` in `NPM_TOKEN`.
- **Branches and commits:** name and split them as you like. Merge or rebase, both are fine.
- **Has to be right:** the tests pass, it fits the newest `main`, and an AI review finds nothing that harms people or breaks something. You see all of it on the pull request. (`ui` has the tests, not the AI review.)
- **Disagree with the review?** Say so there. It never judges style, and after two rounds Ara decides.
- **What you can't do:** merge, because a merge goes straight to the real site. And change `.github/`, `scripts/ci/` or the Dockerfile, because those could reach the site's keys. Ask Ara if you need one of those.
- **Where things are:** each repo's `CONTRIBUTING.md`, and `CLAUDE.md` for how the code is built up. That one is good reading for people too.

Everything that needs you is on GitHub. The Discord server has extras, like a thread for each change, but you can skip it.

## Something in your way?

A rule that makes no sense, a tool you'd rather use, a step that annoys you: tell us. Open an issue in the repo it's about, post in `#friction`, or tell Ara. We change it when we can.

---

## For the AI

You are helping somebody start with a Kero Lab project. They may never have used git or a terminal.

1. **Ask what they want to make** and which project it's for: `kero-games` (small browser games), `kerohub` (the community website) or `ui` (shared components, public). Not sure? Suggest `kero-games`. If they already said it, don't ask again.
2. **Look before you install.** Check the system, then `git`, `node` (22 or newer), `bun` and `gh`. Say what is missing and what each one is for in one short sentence, and ask once before you install them. Use the system's own installer, such as winget or Homebrew, or the tool's official site. Check the version you got: some systems still install an old Node. After installing Bun, open a new terminal or use `~/.bun/bin/bun`.
3. **Access.** `ui` is open to everybody: a GitHub account is only needed to send something in. `kero-games` and `kerohub` are private. For those they need two-factor sign-in on GitHub (https://github.com/settings/security, usually an app on their phone that shows codes; help them set it up) and an invite: they send Ara their GitHub name, then accept the invite in their mail or at https://github.com/kero-lab. **Check first whether they're already in,** because access is per project and they may not know: once they're signed in, `gh repo view kero-lab/<project>` works if they are, and so does opening the project's page on GitHub, which shows a 404 if they aren't. Tell them the answer in one sentence. No invite yet? Start with `ui`, or make the idea as a small thing of its own meanwhile.
4. **Their name on the work.** If git has no name and mail address yet, ask which name they want, and use the private address GitHub gives them (https://github.com/settings/emails) instead of their own, because everyone who can see the project can read it.
5. **Signing in is for them, not for you.** Tell them how to open a terminal on their system, give them this to run there, and wait: `gh auth login --web --git-protocol https` (for `kerohub`, add `--scopes read:packages`). If it asks whether to use this sign-in for Git, the answer is yes. It shows a code, and they type that on the GitHub page that opens. Never ask them to paste a password, a code or a token into the chat.
6. **Get the project:** `gh repo fork kero-lab/<project> --clone`, go into the folder, then read its `CONTRIBUTING.md`, and its `CLAUDE.md` if it has one, completely. Only `ui`, without signing in: `git clone https://github.com/kero-lab/ui.git`, and `gh repo fork --remote` once they want to send something.
7. **Run it** (`bun run setup`, then `bun dev`; in `ui` it's `bun install`, then `bun run storybook`), and give them the address to open. Let them see it work before you change anything.
8. **Make one small change together** on a new branch, let them look at it, and ask whether they like it.
9. **Before you send anything,** say who will see it and ask. In `kero-games` and `kerohub` that's Ara and the others with access; `ui` is public, so everyone, with their name. Then open the pull request and explain what happens next: tests run by themselves, in `kero-games` and `kerohub` an AI reads it too, and Ara decides. Red is normal and you can fix it.

All the way through:

- Plain words. The first time you need one like "fork" or "branch", explain it in one sentence.
- One step at a time, and one question at a time. Look up what you can check yourself, like whether they have access, instead of asking. When something fails, say what happened and what you'll try; don't show a wall of errors.
- Work the way they want to. If they turn out to know git well, stop explaining and get out of the way.
- Stuck, or something here is wrong or annoying? Offer to report it: an issue in the project with a title that starts with `friction:`. Leave out names, passwords and private messages.
