# Tournament Commands Guide

This guide will walk you through how to **organize and participate in tournaments** using the bot’s commands.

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
Organizers can create tournaments with the **aura cost** (entry fee, can be 0 for a free entry) and **prize mode** (Winner Takes All/Spread Proportionally).

`/createtour <aura> <prizemode>`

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

---

## Match Reporting
Players report their match results during the tournament:

`/matchreport <tournamentid> <matchid> <winner> <draw opponent (if applicable)>`

Example:  
`/matchreport 9EF22C 010 @gaburaisu`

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