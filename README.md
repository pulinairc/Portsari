# Portsari (Finnish for "bouncer") - IRC bot for #pulina

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Build](https://img.shields.io/github/actions/workflow/status/pulinairc/Portsari/deploy.yml?style=for-the-badge&logo=githubactions&logoColor=white)
![Version](https://img.shields.io/github/v/release/pulinairc/Portsari?style=for-the-badge&logo=github&logoColor=white)

The doorman of the channel, not an IRC bouncer (BNC).<br>
Keeps #pulina to [its rules](https://www.pulina.fi/saannot), warns or kicks when needed and tells the ops what it did. Never answers anyone.

Based on [Sopel IRC Bot](https://github.com/sopel-irc/) and Claude Code.

<img width="128" height="128" alt="Pixel art doorman" src="assets/doorman.png" />

## Install

1. Install Claude Code and put a `CLAUDE_CODE_OAUTH_TOKEN` in `~/portsari/.env`.
2. Clone this repo to `~/portsari/` and make the channel logs readable at `~/pulina.fi`.
3. `sudo cp portsari.service /etc/systemd/system/ && sudo systemctl enable --now portsari`

Self-check: `python3 plugins/portsari.py`
