# Portsari IRC bot

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Build](https://img.shields.io/github/actions/workflow/status/pulinairc/Portsari/deploy.yml?style=for-the-badge&logo=githubactions&logoColor=white)
![Version](https://img.shields.io/github/v/release/pulinairc/Portsari?style=for-the-badge&logo=github&logoColor=white)

**Portsari (Finnish for "bouncer") keeps #pulina in order. Not to be mistaken for an IRC bouncer (BNC).**

Watches the channel against [its rules](https://www.pulina.fi/saannot), warns or kicks when needed and tells the ops what it did. Never answers anyone.

Based on [Sopel IRC Bot](https://github.com/sopel-irc/) and Claude Code.

<img width="128" height="128" alt="Pixel art doorman" src="assets/doorman.png" />

## Features

### Watches the channel

* Claude reads the new talk against the rules every 10 minutes, and at once when a quick check sees it heating up
* Reads the channel logs since 2008 to judge someone by their pattern, not by one line
* Calms an argument with a friendly word before anyone breaks a rule

### Acts step by step

* Three levels: mild gets 3 counted warnings and then a kick, medium a warning, kick, short ban and ban, severe a kick at once. Records last a day, 7 days and 90 days
* Kicks the most brutal slurs right away, never for talking about a word or what others say
* Shows when the line was said and, when it fits, the line itself with its ugly words starred
* Reads the mood first: dark jokes and rough talk are fine when nobody minds
* Keeps the channel Finnish only
* Never touches ops or the channel's bots

### At the door

* Gives a voice to people who join, to a new nick once the nick has been checked
* Kickbans known spam bots, also those already on the channel, and kicks offensive nicks
* Kickbans a bot that keeps coming back from one address with a new random nick, for a day
* Moderates the channel for a while (+m) when newcomers get kicked one after another, so regulars keep talking

### Tells the ops

* A private message to the ops about what it did and why
* A phone alert for serious cases
* Private notes to the owner about bad vibes that are not rule breaks

## Install

Install Claude Code, put a `CLAUDE_CODE_OAUTH_TOKEN` in `~/portsari/.env` and make the channel logs readable at `~/pulina.fi`. Then:

```bash
git clone https://github.com/pulinairc/Portsari.git ~/portsari
sudo cp ~/portsari/portsari.service /etc/systemd/system/
sudo systemctl enable --now portsari
```

Self-check:

```bash
python3 plugins/portsari.py
```
