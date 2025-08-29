# Tournament Commands Guide

This guide will walk you through how to **organize and participate in tournaments** using the bot’s commands.

Tooltip for commands : 
- <> => required parameter
- [] => optional parameter

---

## 📌 Table of Contents
1. [Creating a Tournament](#creating-a-tournament)
2. [Joining & Leaving](#joining--leaving)
3. [Starting a Tournament](#starting-a-tournament)
4. [Match Reporting](#match-reporting)
5. [Dropping Players](#dropping-players)
6. [Managing Rounds](#managing-rounds)
7. [Leaderboard](#leaderboard)

---

## Creating a Tournament
Organizers (selected via server Admins via `/setorganizer <user>`) can create tournaments with the **aura cost** (entry fee, can be 0 for a free entry), **prize mode** (Winner Takes All/Spread Proportionally), **Top Cut mode** (Rank based, Points based) and may personalize the title and description.

`/createtour <aura> <prizemode> <cuttype> [pointsrequired] [title] [description]`

### Prize Mode

#### Winner Takes All
100% of the cashprize is going to the winner.

#### Spread Proportionally

##### No Top Cut : 
- 1st: 50% (of the total cashprize)
- 2nd: 25%
- Top 4: 12.5%

##### Top 4 Cut : 
- 1st: 50%
- 2nd: 25%
- Top 4: 12.5%

##### Top 8 Cut : 
- 1st: 40%
- 2nd: 20%
- Top 4: 10%
- Top 8: 5%

##### Top 16 Cut : 
- 1st: 35%
- 2nd: 18%
- Top 4: 8.5%
- Top 8: 4%
- Top 16: 2%

##### Top 32 Cut : 
- 1st: 30%
- 2nd: 15%
- Top 4: 7.5%
- Top 8: 3%
- Top 16: 1.5%
- Top 32: 0.75%

### Top Cut Type

#### Rank Based

- After Swiss Rounds, the X best players (determined automatically) are qualified to the top cut.

###### Rank Based Cut based on players

- Between 4 and 7: No Top Cut
- 8 players: Top Cut of 2
- Between 9 and 16 players: Top Cut of 4
- Between 17 and 64 players: Top Cut of 8
- Between 65 and 256 players: Top Cut of 16
- 257 or more players: Top Cut of 32

#### Points Based

- After Swiss Rounds, all players having X points (determined automatically or set via the [pointsrequired] parameter on the create command) or more are qualified to the top cut.

###### Points Based Cut based on rounds

(Total Swiss Rounds (Phase 1 + Phase 2 or just Phase 1) / 2) * 3 + 1

For example, with a tournament with 6 Swiss Rounds with a Points Based Top Cut :

(6 / 2) * 3 + 1 = 10 points needed to qualify to Top Cut (so 3 wins and 1 tie, or 4 wins)

---

## Joining & Leaving
Players can join or leave an existing tournament using its **tournament ID**.

- **Join a Tournament**
`/join <tournamentid>`

If you are an organizer, you may also join a user on their behalf:
`/join <tournamentid> <user>`

- **Leave a Tournament**
`/unjoin <tournamentid>`

Organizers can also remove users on their behalf:
`/unjoin <tournamentid> <user>`

---

## Starting a Tournament
Once enough players have joined, the organizer can start the tournament:

`/starttour <tournamentid>`

⚠️ Only the organizer can run this command.

### Swiss Rounds and Phase 2 (Day 2) based on players

Once the tournament has started, the bot will calculate rounds, phase 2 (or Day 2) and top cut requirements, based on the amount of player that joined:

- Less than 4 players: The tournament cannot start.
- Between 4 and 8 players: 3 Swiss Rounds (Phase 1 only)
- Between 9 and 16 players: 4 Swiss Rounds (Phase 1 only)
- Between 17 and 32 players: 5 Swiss Rounds (Phase 1 only)
- Between 33 and 64 players: 6 Swiss Rounds (Phase 1 only)
- Between 65 and 128 players: 8 Swiss Rounds on a Two-Day mode (5 Swiss Rounds on Phase 1, 2 Swiss Rounds on Phase 2)
- Between 129 and 256 players: 9 Swiss Rounds on a Two-Day mode (6 Swiss Rounds on Phase 1, 2 Swiss Rounds on Phase 2)
- Between 257 and 512 players: 10 Swiss Rounds on a Two-Day mode (8 Swiss Rounds on Phase 1, 2 Swiss Rounds on Phase 2)
- Between 513 and 1024 players: 11 Swiss Rounds on a Two-Day mode (8 Swiss Rounds on Phase 1, 3 Swiss Rounds on Phase 2)
- Between 1025 and 2048 players: 12 Swiss Rounds on a Two-Day mode (8 Swiss Rounds on Phase 1, 4 Swiss Rounds on Phase 2)
- 2048 players or more: 13 Swiss Rounds on a Two-Day mode (9 Swiss Rounds on Phase 1, 4 Swiss Rounds on Phase 2)

---

## Match Reporting
Players report their match results during the tournament:

`/matchreport <tournamentid> <matchid> <winner> [draw opponent (if applicable)]`

Example:  
`/matchreport 9EF22C 010 @gaburaisu`

Or, for a draw:

`/matchreport 9EF22C 010 @gaburaisu @shaovg`

The tournament ID and the matches IDs are always visible to make it easy to report results.

---

## Dropping Players
Organizers may drop participants from an ongoing tournament.

`/drop <tournamentid> <user>`

This command should be used before the dropped used can report their current round result. Dropping an user makes their opponent automatically win the match.

---

## Managing Rounds
Organizers have tools to manage errors or confirm results:

- **Reset Round** (if mistakes were made in reporting, this will reset the last round):
`/resetround <tournamentid>`

- **Validate Results** (lock in all results for the round and move to the next one/finish the tournament):
`/validate <tournamentid>`

---

## Leaderboard
View the **top performers** across tournaments:

`/tourleaderboard`

This shows standings based on tournament wins, match wins and prize gained.

---