---
name: datatailr-connect
description: Start here for any Datatailr task when you are not logged in or no dt command works yet. Makes sure the datatailr SDK is available, and installs it in a project virtualenv when it is missing, then logs in to the user's Datatailr installation with a browser approval. Then hands over to the other datatailr skills. Use it when the user mentions Datatailr and no dt command works yet, or asks to connect, log in, set up or get started with Datatailr. Do not use it for work inside an installation that is already connected.
---

# Connect to Datatailr

This skill makes sure that the Datatailr SDK is available and logs in to the user's Datatailr installation. It does not build or deploy anything. When it is done, step 5 hands over to the other `datatailr` skills. Follow the steps in order, because later steps depend on earlier ones.

Authentication uses **browser login**. You start the login, the user approves it in their browser, and the CLI saves the session. You never see, ask for, or store a password.

All commands in this skill are bash commands. Claude Cowork runs them in its Linux virtual machine on every host, Windows included, so use them as written there. In Claude Code on Windows, run them with the Bash tool, which uses Git Bash, and not with the PowerShell tool. The one difference there is the venv layout. A venv created on Windows keeps its programs in `.venv/Scripts`, so read `.venv/Scripts` wherever this skill says `.venv/bin`.

## 0. Find the SDK

Check whether the `datatailr` SDK and its `dt` CLI are already on the `PATH`:

```bash
command -v datatailr dt
```

If it prints two paths, the SDK is ready: skip step 2, and run `datatailr`, `dt` and `python` by name in every later command. If it prints one path or none, do step 2.

## 1. Create an isolated project directory

Do the whole task in a fresh, writable subdirectory. Never work in the workspace root, because it can be read-only (for example `.agents` mounted read-only in some sessions).

```bash
mkdir -p ./datatailr-project-<short-descriptive-name>
cd ./datatailr-project-<short-descriptive-name>
```

Keep the generated code here, so the task is self-contained and can be repeated.

## 2. Install the SDK in a project venv, only when step 0 found none

```bash
python -m venv .venv
.venv/bin/python -m pip install --upgrade datatailr
.venv/bin/python -m datatailr setup-cli --no-login
```

If `python` does not exist, use `python3` for the first command. The last command writes `.venv/bin/dt`.

Keep the venv inside the project directory (`.venv`), not system-wide. The shell does not keep an activated venv or an exported `PATH` between commands. Do not activate the venv. In every later command of this skill, replace `datatailr` with `.venv/bin/python -m datatailr`, `dt` with `.venv/bin/dt` and `python` with `.venv/bin/python`. You can also put the venv's `bin` directory on `PATH` at the start of each command that needs `dt`:

```bash
export PATH="$(pwd)/.venv/bin:$PATH"
```

## 3. Install the Datatailr agent skills

With this plugin, the `datatailr-*` skills are already available to you, so skip this step. If they are not, run this from inside the project directory:

```bash
datatailr setup-skills --force
```

The command installs the `datatailr-*` skills into `./.agents/skills`, which Codex, Cursor and Copilot read, and links them from `./.claude/skills` for Claude Code. On Windows without Developer Mode it copies them into `.claude\skills` instead and says so.

## 4. Sign in through the browser

Find the installation URL. Use the one the user gave. If there is none, use `$DATATAILR_BASE_URL` if it is set. Otherwise ask the user. The URL is not a secret.

Then check whether the user is already logged in to that installation. The CLI keeps its session in `~/.dt/remote_client/remote_client.cfg`. That file holds the session token, so never print it. Read the URL alone with:

```bash
python -c 'import json, os; print(json.load(open(os.path.expanduser("~/.dt/remote_client/remote_client.cfg"))).get("base_url", ""))'
```

Compare it with the URL you found. Ignore a trailing slash and the case of the host. If the user gave no scheme, add `https://` to the URL you found, because the CLI saves the URL with it. If the file is missing or the URLs differ, continue with the login.

If the URLs match, check the session without requesting access to the user directory.

```bash
python -c 'from datatailr import is_remote_logged_in; raise SystemExit(0 if is_remote_logged_in() else 1)' && echo logged-in
```

If the command prints `logged-in`, skip to step 5. A permission error on a specific command does not mean the session expired.

Run the login on the same machine as the browser. The CLI listens for a callback on that machine's loopback address for up to ten minutes. If your shell is remote, have the user run the command in their local terminal where they will use the SDK.

```bash
DATATAILR_BASE_URL="<base-url>" datatailr login --browser --url "<base-url>"
```

Keep the CLI running while the user signs in and selects the permissions they want to grant. If the browser does not open automatically, share only the approval link printed after `Open this URL in your browser to log in:`. Never ask for a password, the callback URL, or a token.

The CLI installs the remote `dt` command after successful approval. Verify the saved installation URL and repeat the session check above before continuing. If the user declines, stop.

## 5. Hand over

To build or deploy something, read the [`datatailr`](../../skills/datatailr/SKILL.md) skill and follow the skill it names. To look at jobs, runs or logs, read [`datatailr-job-observability`](../../skills/datatailr-job-observability/SKILL.md).

The skills you hand over to run `dt` and `python`, and a deploy script starts `dt` by name. With the SDK from step 0, both work as they are. With a project venv from step 2, keep using `.venv/bin/python` and `.venv/bin/dt`, and put the venv's `bin` directory on `PATH` in the same command:

```bash
PATH="$(pwd)/.venv/bin:$PATH" .venv/bin/python deploy.py
```

If the `datatailr-dashboard` plugin is installed, it finds an SDK from step 0 on the `PATH` on its own, and `/dt` opens the pane. With a project venv from step 2, give the user the absolute path `<project>/.venv/bin/datatailr` instead. Use the absolute path of the project directory from step 1. On Windows the path is `<project>\.venv\Scripts\datatailr.exe`, with the `.exe` suffix, because the plugin checks the exact path. Tell them to set it as the plugin's `cliPath` option with `claude plugin configure datatailr-dashboard`.

## Troubleshooting

- **`setup-skills` fails with a permissions error**: make sure that you are inside the project subdirectory from step 1, not the workspace root.
- **`login: error: unrecognized arguments: --browser`** Run `python -m pip install --upgrade datatailr` in the SDK environment. If the flag is still unavailable, report that the installed SDK lacks browser login.
- **Browser authorization timed out.** Check that the browser and CLI are on the same machine and restart step 4 with a fresh link.
- **"Native dt CLI detected on this system"**: you are running inside Datatailr, where `dt` is already installed and the remote CLI is not needed. Continue with the native `dt`.
- **A `dt` command fails with "Not authenticated or session expired"**: the session expired. Repeat step 4.
