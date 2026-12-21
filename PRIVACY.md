# Privacy policy (this fork)

This is a fork of Bloxkeep with the original author's telemetry removed. It runs on your PC and has no accounts of its
own. This file replaces the original policy, which described reports to the original author's servers that this fork
no longer makes.

## What this fork does not do

- **No online count.** The minute-by-minute "open now" note, the goodbye note, the PC id made from Windows' MachineGuid
  and the uninstaller's "removed" note are switched off. `countOnline` is forced off in `prefs.json`, and the setting
  cannot turn it on. Only a server you point `BLOXKEEP_ONLINE_URL` at yourself is ever contacted for it.
- **No update poll of the author's bot.** The 5-minute check of the original author's bot for the newest version is off.
- **Updates come from this repository** (`github.com/Webcreator3478/roblox-account-manager` releases), not from the
  original author's. Builds made with `scripts\build.bat` and the web installer use the same repository.
- **The original author's servers are refused inside the app.** Every HTTP agent the app builds (`ui-gpui/src/net.rs`)
  refuses requests to `bloxkeep-bot.bloxkeep-app.workers.dev` and `letanlex.id.vn` before anything is sent. That covers
  Game stats' Community, shared choices, reading measurements and pictures, and Control from Discord, which used those
  hosts.

## What this has not been audited for

The guard is a safety net, not a proof. Not every file of the app has been read line by line, so something else could
still try to reach a host that is not on the guard's list. If you find one, please open an issue.

## What stays on your PC

Your accounts (cookies, passwords if you saved them, authenticator keys) are kept in `vault.rmv`, encrypted with your
master password (AES-256-GCM, key from PBKDF2-HMAC-SHA256 with 600,000 iterations). The master password is never
stored. The other files in the data folder, and how they're protected, are listed in
[Data and security](README.md#data-and-security).

## What still leaves your PC, and when

| Where | When, and what |
|---|---|
| Roblox's API hosts (`*.roblox.com`, and `*.robloxapp.vnggames.com` for Roblox VNG accounts) | Only for accounts you added: signing in (the password only goes to `auth.roblox.com`), session and ban checks, status checks, game, server, friend and player lookups, join tickets, the newest Roblox version |
| `www.roblox.com` | The browser sign-in window, profiles, and the join link handed to Roblox |
| `*.rbxcdn.com` | Avatars and game pictures |
| Roblox's captcha providers (Arkose Labs, HUMAN Security) | Only in the puzzle window, when Roblox asks for a captcha during password sign-in |
| GitHub (`github.com`, `api.github.com`, `raw.githubusercontent.com`) | Checking for and downloading updates of this fork (can be turned off in **Settings**), and reading the Roblox watch's findings about Roblox builds (`multi-status.json`, from the original project's `roblox-status` branch). No account data is sent, but GitHub sees your IP address |
| Microsoft (`go.microsoft.com`) | Only when WebView2 has to be installed |
| Cloudflare Quick Tunnel (`trycloudflare.com`) | Only after you start remote viewing in **Accounts › Game monitor**. The temporary link serves the list of Roblox windows and live video from the window a viewer selects. Anyone with the full link can watch. The session ends when you stop it, lock the app, quit, or after two hours |
| Node.js and GitHub release assets | Remote viewing downloads the video and tunnel tools when you first turn it on. No account data is sent with the downloads |
| Your Discord webhook (`discord.com`) | Only when you turn on **Settings › Discord**: account names (or **Account 1**, **Account 2**… when hidden), game names, play time, sessions, PID, RAM, and links to Roblox's own pictures. Never cookies or passwords |
| The original author's feedback service (a Cloudflare Worker that forwards to his Discord) | Only when you press **Send** in **Send feedback**: your message, a contact if you give one, versions, the language and, if ticked, the end of `error.log` with account names, ids and secrets removed. **See exactly what will be sent** shows it first. Do not press Send if you do not want the original author to receive it |
| The backup folder you choose | A copy of the encrypted vault; a OneDrive or Google Drive app may sync it |

## Removing everything

Uninstalling removes the program. Your accounts and settings are deleted too when you tick **Also delete my accounts and
settings** in the uninstaller; backups in your backup folder are never touched. See [Uninstall](README.md#uninstall).

## Questions

Open an issue at https://github.com/Webcreator3478/roblox-account-manager/issues.
