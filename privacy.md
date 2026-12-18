---
layout: default
title: RetroBuddy Privacy Policy
permalink: /privacy/
---

# RetroBuddy Privacy Policy

*Last updated: December 18, 2026*

RetroBuddy ("the bot") is a Discord bot for RetroAchievements communities, operated by Trox ("we"). This policy explains what data the bot stores, why, and how you can delete it. RetroBuddy is not affiliated with Discord or RetroAchievements.

## 1. Data we store

*About you, only if you use the related commands:*
- Your Discord user ID.
- If you link a RetroAchievements (RA) account with `/link`: your RA username and RA user ID (ULID), the date you linked it, your Discord language setting (e.g. "es-ES", so direct messages from the bot reach you in your language). While a link is pending we also store a temporary verification code, which expires after 15 minutes.
- If the bot cannot send you a direct message about your account (another Discord user verified the RA account you had linked, or a server administrator removed or restored one of its badges): a notice with that RA username, or with the server name, the badge and the reason the administrator gave, and the date. It is shown to you after your next command and deleted then, or after 30 days.
- If you join a server event (challenge, race or raid): the event, your Discord user ID, the RA user ID you joined with, and when you joined or left. For a race, also your status, place and finish time; for a raid, the achievements that counted as damage (achievement, game, points and date). When the event closes, whether your participation counted as active (you stayed in and earned at least one achievement, or enough raid damage).
- The RA username of every RA account that appears in an event or a badge, kept once per account and refreshed when the account is linked again.
- If you earn a challenge, race or raid badge: the badge, the event, your RA user ID, your Discord user ID and the date. If a badge is removed, we store when and whether it was the account owner or a server administrator (never which administrator).
- If you take part in a duel: the duel (server, channel, game, goal, length, start and end), for each side the Discord user ID and RA user ID, whether they finished, were disqualified or gave up, and when they reached the goal, plus the result. Your duel record (wins, losses and draws) is computed from these and shown in `/profile`. If you are a Supporter: your Discord user ID and until when the plan is active.
- If a server gives roles for milestones (active participations, badges or streaks in its events): which milestone role the bot gave you, your Discord user ID and when.
- If you have a linked RA account: which of the bot's servers you are a member of (for the server rankings) and whether you chose not to appear in a server's rankings; and your public RA progress (hardcore points, and for each game in the bot's catalog that you played: achievements earned in hardcore and softcore, beaten and mastery awards with their dates, and the date of your last achievement), refreshed from the RA API every few hours, or within minutes of a points change if you follow the bot's RA account. Your hardcore point total is also saved at the start of each week and each month, to count the points gained in a server summary; these copies are deleted after 70 days.
- If you turn off event notices with `/reminders`: your Discord user ID and the kind of event (challenge, race or raid) you turned off. No linked RA account is needed.
- If you turn on the achievement live feed in a server with `/live-feed-me`: that server, when you turned it on, and where the bot stopped reading your recent RA achievements (so nothing is announced twice).
- If you have a linked RA account and follow the bot's RA account (so that your single achievements are announced and your server ranking data stays up to date), whether or not you use the live feed: your RA user ID, your hardcore point total as last seen (checked every 30 seconds to 5 minutes) and since when you follow it. These are deleted when you stop following the bot's account or unlink. The bot's follower list is public on RetroAchievements: anyone there can see that you follow it, though not in which servers you use it.
- If you buy a paid plan through Ko-fi: what Ko-fi sends us about the payment (your email address, the name you gave on Ko-fi, the plan, amount, date and transaction ID), the server or Discord user the plan is for, and when the plan was active. We use it to activate the plan, to answer payment questions or disputes, and for tax records.

*About servers:* the server ID, its bot settings (channels, roles and role names, reminders, language), the role the bot created for each open event, and the alerts it sent to the server's administrators in the last 30 days, its challenges, races and raids (game or console, name, dates) and, if the bot was removed from it, when.

*Public game data:* a local copy of the public RetroAchievements game catalog and play-time statistics. It contains no personal data.

## 2. Data we do not store

We do not store message content, your Discord username, avatar, IP address or RA password or API key, nor your email address unless you buy a paid plan. The bot uses only slash commands and does not read server messages. It reads server member lists only to know which users with a linked RA account belong to each server; members without a linked account are not stored. Payments are handled by Ko-fi and PayPal; we never see card or bank details.

## 3. How we use it

Only to provide the bot's features: verifying that an RA account is yours, running events, announcing achievements, awarding badges, activating paid plans, showing profiles, progress, comparisons and server rankings, and applying server settings. Server rankings, comparisons between members, the list of members who played a game, the milestone roles each member holds and the server summaries (points gained, masteries and beaten games of the period, if the server turns them on) are visible to the members of that server. To do this the bot queries the public RetroAchievements API with your RA username or ID. Profile responses are cached in memory for a few minutes to limit requests. We do not sell or share your data, use it for advertising, or train AI models on it.

## 4. Third parties

- Discord, which delivers the commands and responses (see Discord's privacy policy).
- RetroAchievements, which receives the bot's API requests (see RetroAchievements' privacy policy).
- Ko-fi and PayPal, which process payments for paid plans (see their privacy policies).
- The hosting provider where the bot and its database run.

## 5. Retention

Your data is kept while you use the bot. Pending verification codes are deleted when they expire or are used. The record that you belong to a server is deleted when you leave it or the bot is removed from it. The record of a milestone role is deleted when the bot takes the role away, when you leave the server or when the milestone is removed. When the bot is removed from a server, that server's settings, challenges, races, raids, duels, their badges and sign-ups, and its announcer opt-ins are deleted 30 days later (kept until then in case the bot is added back). Payment records are kept for as long as tax law requires, even after the plan ends or you erase your other data. Technical logs record commands and RA request paths without personal data.

## 6. Your choices

- `/ranking exit` removes you from a server's rankings and summaries (`/ranking enter` undoes it).
- `/unlink` removes your link, your sign-ups to open events, your server memberships and your RA totals. The bot takes away your milestone roles. Badges you earned stay attached to your RA account, without your Discord ID. Your duel results also stay with your RA account, without your Discord ID; open duels count as given up.
- `/erase-data` permanently deletes everything linked to your Discord ID: link, pending code, pending notices, sign-ups, `/reminders` choices, server memberships, RA totals, milestone roles and the badges you earned with that Discord account. Your side of every duel is made anonymous (the other duelist keeps their result) and your Supporter mark is deleted. In a raid that is still open, your damage is removed and the boss gets that health back; in a closed raid, your damage stays on the boss, but without your Discord ID or RA user ID. The stored RA username is deleted when nothing else points to that account. Badges already detached by an earlier `/unlink` can no longer be traced to you. Payment records are kept as described in section 5.
- You can also ask us for a copy of your data, to correct it, or to stop a particular use of it, at [retrobuddy.support@gmail.com](mailto:retrobuddy.support@gmail.com).

## 7. Children

The bot is intended for users who meet Discord's minimum age in their country.

## 8. Changes

We may update this policy. The date at the top shows the latest version; significant changes will be announced in the [official RetroBuddy Discord server](https://discord.gg/wMP2tafrYY).

## 9. Contact

[retrobuddy.support@gmail.com](mailto:retrobuddy.support@gmail.com)
