# Moving to a new machine

Most of task-a-llama lives in git, but a handful of files that matter do not: API tokens, sync bookmarks, local Vikunja data, and Claude Code's per-project memory. This guide lists everything, says how each item gets to the new machine, and gives the steps in order.

If every slug you use is a Vikunja Cloud slug, the move is short: your task data stays with Vikunja Cloud, so only client-side files need to come across. Local Docker slugs add a backup-and-restore step.

## Inventory

| Item | Location | In git? | How it gets to the new machine |
| --- | --- | --- | --- |
| Framework | `~/src/task-a-llama` | Yes (public) | `git clone` |
| `config.yml` | Framework repo root | No (gitignored) | Copy it, or recreate from `config.example.yml` |
| Vikunja source checkout | `repos/vikunja/` in the framework repo | No (gitignored; upstream source) | Re-clone if you want it (see below) |
| Public skills | `~/src/task-a-llama-skills` | Yes (public) | `git clone` |
| `/tal` skill link | `~/.claude/skills/tal` | No (symlink) | Recreate with `ln -s` |
| Private overlay | `task-a-llama` package in your dotfiles repo | Yes (private dotfiles) | Clone dotfiles, `stow task-a-llama` |
| Active slug | `~/.config/task-a-llama/active` | No | Copy, or run `bin/mode.sh <slug>` |
| Per-slug URL + API token | `~/.config/task-a-llama/<slug>/env` | No (**secret**) | Copy securely, or mint a new token with `bin/first-run.sh <slug>` |
| Sync bookmarks | `~/.config/task-a-llama/<slug>/sync-state.json` | No | Copy (see "Why copy sync-state.json") |
| Local stack data | `~/vikunja-<slug>/` (`db/`, `files/`, `.env`) | No | `bin/backup.sh` on the old machine, `bin/restore.sh` on the new one |
| Binary snapshots | `backup.binary_dir` (default `~/backups/task-a-llama`) | No | Optional; copy the latest `.tgz` at least |
| Data repo (SQL dumps) | `sources.data.local` | Yes, if you created a remote | `git clone` |
| Backup LaunchAgent | `~/Library/LaunchAgents/com.task-a-llama.backup.plist` | No (generated with absolute paths) | Re-run `bin/install-launchd.sh <slug>` |
| Claude Code project memory | `~/.claude/projects/<encoded-path>/memory/` | No | Copy (see "Claude Code memory") |
| Global `CLAUDE.md` section | `~/.claude/CLAUDE.md` | Your dotfiles, if you keep it there | Comes with your dotfiles |
| Slack / Gmail / Linear access for `/tal sync` | claude.ai connectors | n/a | Follows your Claude account; sign in on the new machine |

### Why copy sync-state.json

`sync-state.json` holds the high-water marks for `/tal sync slack`, `sync linear` and `sync gmail`, plus the Slack To-dos seen-set. Without it nothing breaks, because the per-task meta blocks still prevent duplicates. The next sync falls back to a full scan, though, and the Slack To-dos pass re-baselines, offering again items you had already skipped.

### Claude Code memory

Claude Code keys per-project memory on the absolute path of the working directory, with `/` replaced by `-`. For a framework checkout at `/Users/you/src/task-a-llama` the directory is `~/.claude/projects/-Users-you-src-task-a-llama/memory/`. If the new machine uses the same username and checkout path, copy the directory as-is. If the path changes, rename the directory to match the new path.

## On the old machine

1. **Push everything.** Check each repo for uncommitted changes, unpushed branches and stashes:

   ```bash
   for r in ~/src/task-a-llama ~/src/task-a-llama-skills <dotfiles-repo>; do
     echo "== $r"
     git -C "$r" status -sb
     git -C "$r" stash list
     git -C "$r" log --branches --not --remotes --oneline
   done
   ```

2. **Local slugs only: take a final backup and stop the stack.**

   ```bash
   ./bin/backup.sh <slug> --push   # or --commit, then push the data repo by hand
   ./bin/down.sh <slug>
   ```

   Copy the newest `.tgz` from `backup.binary_dir`. It is the only backup that includes attachments.

3. **Local slugs only: remove the backup LaunchAgent**, so two machines are not committing to the same data repo:

   ```bash
   ./bin/install-launchd.sh <slug> --uninstall
   ```

4. **Bundle the client-side state** that is not in git. The overlay symlink is skipped because the dotfiles restore it.

   ```bash
   tar -czf ~/tal-client-state.tgz -C "$HOME" \
     --exclude '.config/task-a-llama/overlay.yml' \
     .config/task-a-llama \
     .claude/projects/-Users-you-src-task-a-llama/memory
   cp ~/src/task-a-llama/config.yml ~/tal-config.yml
   ```

   Adjust the memory path to match your checkout. **The bundle contains API tokens.** Move it over an encrypted channel (AirDrop, an encrypted disk image, a password manager attachment) and delete both copies once the move is done. If you would rather not carry tokens across, leave out the `*/env` files and mint new tokens on the new machine.

## On the new machine

1. **Install prerequisites.** You need `git`, `yq` (mikefarah, from Homebrew) and `stow`. Local slugs also need Docker, `sqlite3` and `openssl`. See [setup.md](setup.md#prerequisites).

2. **Clone the repos and restore your dotfiles.**

   ```bash
   git clone https://github.com/javabrett/task-a-llama ~/src/task-a-llama
   git clone https://github.com/javabrett/task-a-llama-skills ~/src/task-a-llama-skills
   # Dotfiles: clone your private dotfiles repo, then from its stow root:
   stow -t "$HOME" task-a-llama   # places ~/.config/task-a-llama/overlay.yml
   ```

   Clone the data repo too if you use local slugs with `backup.sh --commit`.

3. **Link the `/tal` skill.**

   ```bash
   mkdir -p ~/.claude/skills
   ln -s ~/src/task-a-llama-skills/adapters/claude-code/.claude/skills/tal ~/.claude/skills/tal
   ```

4. **Restore `config.yml` and the client-state bundle.**

   ```bash
   cp ~/tal-config.yml ~/src/task-a-llama/config.yml   # then check the paths in it
   tar -xzf ~/tal-client-state.tgz -C "$HOME"
   ```

   Restore the dotfiles (step 2) before extracting, so that the `overlay.yml` symlink is already in place. If you left the tokens behind, recreate each slug's env instead:

   ```bash
   ./bin/bootstrap.sh --cloud <slug>   # Cloud slug
   ./bin/first-run.sh <slug>           # paste a newly created token
   ```

5. **Local slugs only: rebuild the stack and restore its data.**

   ```bash
   ./bin/bootstrap.sh <slug> --no-up
   ./bin/restore.sh binary <path-to-latest>.tgz <slug>   # or: restore.sh sql <data-repo>/tasks.sql <slug>
   ./bin/install-launchd.sh <slug>                # optional scheduled backups
   ```

   Log in with your existing Vikunja credentials, not the ones bootstrap prints (see [backup-restore.md](backup-restore.md#credentials-after-a-nuke--restore)).

6. **Select the active slug and verify.**

   ```bash
   ./bin/mode.sh <slug>   # checks the API is reachable, then sets the active slug
   ```

   Then, in a Claude Code session, ask "what's open in vikunja?". The reply should be prefixed `[<slug>]`. Before relying on syncs, run each `/tal sync <source>` once interactively to confirm the claude.ai connectors are signed in.

7. **Optional: Vikunja source checkout.** The framework's docs and skills cite `repos/vikunja/` for authoritative API behaviour:

   ```bash
   git clone https://github.com/go-vikunja/vikunja ~/src/task-a-llama/repos/vikunja
   ```

   Add your own fork as a second remote if you work on upstream PRs.

## Decommissioning the old machine

- If you minted new API tokens, revoke the old ones in Vikunja (Settings -> API Tokens).
- Delete `~/tal-client-state.tgz` and `~/tal-config.yml` from both machines.
- Local slugs: once the new machine is verified, `./bin/nuke.sh <slug>` on the old machine removes its copy of the data.
