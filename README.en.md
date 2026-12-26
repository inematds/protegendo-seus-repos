# 🛡️ Protecting your repos

[![Protecting your repos](guia/assets/banner-en.jpg)](https://inematds.github.io/protegendo-seus-repos/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This is a guide for anyone who keeps code on GitHub (or a similar service) and wants to be ready for the day their account is blocked or hacked. It explains why copying everything to another account on the same service offers little protection and outlines a three-layer setup: a copy with another company, dated snapshots on a drive you own, and, if you like, your own server. It includes the git commands for each step, the limits of free plans, and what would change if you left GitHub for good. You don’t need to install anything to read it: it lays out the approach and method, ready for you to apply.

## 📖 User guide

Complete guide (landing page + step-by-step): **https://inematds.github.io/protegendo-seus-repos/guia/en/**

The full overview, in continuous prose: [docs/VISAO.md](docs/VISAO.md) (in Portuguese).

## The idea in 30 seconds

- **Another GitHub account offers little protection:** it’s the same company, tokens are usually on the same machine, and an automatic mirror copies the damage.
- **The 3-2-1 rule:** 3 copies, 2 locations, 1 off-site — and at least one copy your everyday machine can’t delete.
- **Three layers:** GitLab on an unaffiliated account (a token that can push but not delete) + dated snapshots on a drive you own + Forgejo on a VPS (optional).
- **Test the recovery** with 3 repos before you need it.
- **Leaving for good** is costly (links, Pages, CI, deploys). What really removes the dependency is putting a **custom domain** in front of your pages.

## Extra layer: your agents' work

The code is saved, but Claude Code and Codex sessions, memories and rules stay only on your computer. The script [`backup-sessoes.sh`](https://github.com/inematds/execucao-longa/blob/main/tools/backup-sessoes.sh), from the execucao-longa project, makes a daily copy to another disk, never deletes the mirror and has a restore command. It does not use AI.

Conversations may contain pasted keys: restrict access to the copy. A disk in the same machine does not cover loss of the machine. claude.ai chats are not included.

## How much it costs

The guide is free, and the basics work with free software and the free plans from GitHub and GitLab, without using any AI. You need a drive with enough space. You only pay if you want to rent a server (VPS) for the off-site copy or a bigger plan: check the price on the official site.

- **🧠 AI:** No step uses AI. You don't need an AI subscription, and you won't use up any plan limits.
- **⚙️ Software, no AI:** git and the daily routine run on your computer: they create the mirror, take the daily snapshot, and clean up old snapshots. They don't use AI.
- **🔌 External service:** GitHub (lists and downloads your repos) and GitLab (receives the copy). The free plan on both is enough, with size limits. The VPS is optional and paid.

## The process, from start to finish

| # | Step | Main command | Who does it |
|---|---|---|---|
| 1 | Prevention: 2FA, clean up tokens and keys, protect branches | account dashboard | 🧠 you |
| 2 | Create an unaffiliated backup account (new GitLab account, email, and phone number) | gitlab.com → Register | 🧠 you |
| 3 | Generate a push-only GitLab token (`read_repository` + `write_repository`) and a read-only GitHub token, stored in `tokens.env` (chmod 600) | GitLab: avatar → Edit profile → Access tokens · GitHub: Settings → Developer settings → Fine-grained tokens | 🧠 you |
| 4 | Local mirror of each repo | `git clone --mirror <url> /backup/espelho/<repo>.git` | ⚙️ script |
| 5 | Update the mirror every day | `git -C <espelho> remote update --prune` | ⚙️ timer |
| 6 | Daily snapshot | `mkdir -p <data>` + `git -C <espelho> bundle create <data>/<repo>.bundle --all` | ⚙️ timer |
| 7 | Push to GitLab (creates the private project on the first push) | `git -C <espelho> push <url-gitlab> --all` + `--tags` | ⚙️ timer |
| 8 | Before the full copy: test restoring 3 repos and check the largest ones (GitLab Free: 10 GiB per project, 5 GiB per push) | `gh repo list <conta> --json name,diskUsage` + the commands from step 11 | 🧠 you |
| 9 | First full copy by hand, then the routine on a daily schedule | `/backup/rotina-diaria.sh` + cron `0 3 * * *` | ⚙️ timer |
| 10 | Weekly off-site copy: the VPS pulls the snapshots (or Forgejo) | on the VPS: `rsync -a usuario@sua-maquina:/backup/fotos/ /backup/fotos/` | ⚙️ timer |
| 11 | Every month: test restoring 3 randomly picked repos | `ls /backup/espelho \| shuf -n 3` + `git clone --mirror <bundle>` + `git push <url> --all` + `--tags` | 🧠 you |
| 12 | Copy the agents' sessions to another disk (see the extra layer) | `backup-sessoes.sh` (execucao-longa project) | ⚙️ timer |

## License

Text licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Made by [INEMA.CLUB](https://inema.club) — open and free content.