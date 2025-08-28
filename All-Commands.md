# Fumble Bot - Complete Command Reference

## Overview

Fumble Bot is a Pokémon VGC oriented Discord Bot where you can track your Showdown ELO ratings and organize tournaments directly in Discord. This document provides a comprehensive list of all available commands.

---

## 🏆 Tournament Commands

For detailed information about tournament commands and their usage, please refer to our comprehensive guide:

**Use `/helptour` command or visit: [Tournament Commands Guide](https://github.com/GaburaisuVGC/fumble_bot_reloaded/wiki/Tournament-Commands-Guide)**

The tournament system includes commands for:
- Creating and managing tournaments
- Joining and dropping from tournaments
- Reporting match results
- Managing tournament rounds and validation
- Tournament leaderboards

---

## 📊 ELO Tracking & Ranking Commands

### `/register <showdownname>`
**Description:** Registers your or another player's Showdown username for ELO tracking.
- **Parameters:**
  - `showdownname` (required): Your Pokemon Showdown username (case-sensitive)

### `/unregister <showdownname>`
**Description:** Removes your or another player's Showdown username with for ELO tracking.
- **Parameters:**
  - `showdownname` (required): Your Pokemon Showdown username (case-sensitive)

### `/setshowdownroom <roomname>`
**Description:** Sets your preferred Showdown room for the ELO tracking. Only for Admins/Organizers in your server.
- **Parameters:**
  - `roomname` (required): The Showdown room name where you want to display daily ELO tracking

### `/sdlook <showdownname> [format]`
**Description:** Displays the Showdown username's ELO and GXE in the format tracked by the bot, or a custom format.
- **Parameters:**
  - `showdownname` (required): Your Pokemon Showdown username (case-sensitive)
  - `format` (optional): The format to look up (default: gen9vgc2025reghbo3).

### `/sdrank`
**Description:** Displays the Elo ranking of registered users on your server.

---

## 🎮 Fun Commands

### `/fumble [context]`
**Description:** Indicates that you have just fumbled with this command and wait for other users to vote for 15 minutes.
- **Parameters:**
  - `context` (optional): Additional context about your fumble

### `/clutch [context]`
**Description:** Indicates that you have just clutched with this command and wait for other users to vote for 15 minutes.
- **Parameters:**
  - `context` (optional): Additional context about your clutch

---

## 🤖 General Bot Commands

### `/info`
**Description:** Displays information about Fumble Bot and its commands.

### `/init`
**Description:** Creates your initial user data for the bot. It is not mandatory since most commands will automatically initialize the data if you do not have it already.

### `/rank [user]`
**Description:** Displays your rank and statistics. You can also specify another user to view their rank.
- **Parameters:**
  - `user` (optional): The Discord user whose rank you want to view

### `/rankserv`
**Description:** Server rank list showing all members and their ranks in the server.

### `/rankinfo`
**Description:** Detailed information about the ranking system and how ranks are determined.

### `/setorganizer <user>`
**Description:** Sets a user as an organizer who can create and manage tournaments. Only for Admins in your server.
- **Parameters:**
  - `user` (required): The Discord user who will become an organizer

### `/removeorganizer <user>`
**Description:** Remove an organizer from the list. Only for Admins in your server.
- **Parameters:**
  - `user` (required): The Discord user who will be removed

---

## 📚 Additional Resources

- **All Commands Wiki:** [Complete command documentation](https://github.com/GaburaisuVGC/fumble_bot_reloaded/wiki/All-Commands)
- **Tournament Guide:** [Detailed tournament system guide](https://github.com/GaburaisuVGC/fumble_bot_reloaded/wiki/Tournament-Commands-Guide)
- **GitHub Repository:** [Fumble Bot](https://github.com/GaburaisuVGC/fumble_bot_reloaded)

---

## Command Usage Notes

- Parameters in `<>` brackets are **required**
- Parameters in `[]` brackets are **optional**
- Some commands may require specific permissions
- All commands use Discord's slash command system - start typing `/` to see available commands

---

## Support

If you still need help with any commands or encounter issues, feel free to contact the user gaburaisu on Discord.