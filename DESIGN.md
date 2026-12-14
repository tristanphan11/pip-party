# Pip Party design notes

Pip Party is a party board game in the same genre as other "roll, race, then play a minigame" games. Here is why the game works the way it does, so you can keep the same thinking when you add new things.

## The three problems this update solves

1. **Downtime.** In a 4-player board game you spend about 75% of the time watching other people's turns. If watching is boring, people leave.
2. **Match length.** A party game should fit into one sitting with friends. Long games make people quit halfway, and a quit hurts everyone else in an online match.
3. **No reason to come back.** A game people finish once and never open again has no community. Retention comes from small goals that stretch over days.

## 1. Downtime: give waiting players something to do

| Feature | What it does | Design reason |
|---|---|---|
| **Call it!** | When someone else rolls, everyone else guesses BIG or small. A right call pays 2 coins. | It turns watching into a tiny bet. You care how the die lands, even on a bot's turn. It runs during the turn, so it adds no waiting. The reward is small so it can't decide the match. |
| **Showdown spaces (VS)** | Landing on one starts a quick-draw duel with a rival. Press when you see DRAW! Press early and you lose. | It pulls a second player into someone else's turn, and everyone watches a short, tense moment. Skill (reaction time) mixes with luck (where you land). |
| **Emotes** | Six quick reactions (keys Z X C V B N or the bar on the right). Bots answer sometimes. | Reacting to a friend's bad luck is half the fun of party games. Emotes are a safe kind of chat: no typing, no toxic messages, and they work across languages. |
| **Fast pace** | Other players' turns play 1.6 times faster. Your own turn stays at normal speed. | Your own turn is the exciting part, so it gets full animation. Other turns only need to be readable, not slow. |

## 2. Match length: shorter, but each round matters more

| Feature | Design reason |
|---|---|
| **Round options 3, 5 or 8 (default 5, online 5)** | Five rounds is about 8 to 12 minutes. That is short enough for "one more game". |
| **15-second turn timer online** | One slow or away player can't hold up three others. |
| **Round events** (Coin Shower, Star Sale, Gift Drop, Turbo Dice, Robin Hood, Chest Hop, Showdown Fever) | Each round has its own twist, so rounds don't feel the same. Turbo Dice also makes the board move faster. |
| **Final Frenzy** (last round pays double, and last place gets a free item) | The last round should always be the most exciting. Doubling the stakes and helping the player in last place means nobody has "already lost" going into the finish. This is called *rubber-banding* or a *comeback mechanic*. |

## 3. Coming back: goals beyond one match

| Feature | Design reason |
|---|---|
| **Daily quests** (3 a day, e.g. "Win a Showdown", "Call 3 rolls right") | They give you a reason to open the game today. They also steer people toward features they might not try on their own, like Showdowns or online play. Everyone gets the same quests on the same day, so friends can talk about them. |
| **Daily streak** (bonus tickets, up to 7 days) | Small daily rewards build a habit. The bonus stops growing at 7 days so missing a day doesn't feel like a big loss. |
| **Player level and xp** | You always get progress, even when you lose. Losing still pays some xp, so a bad match doesn't feel wasted. Each level up pays tickets for the Locker. |
| **Party awards** (Minigame MVP, Sharpshooter, Showdown Champ, Moneybags) | Only one person wins the match, but several people can win an award. Feeling good at *something* makes people want a rematch. |
| **Locker cosmetics** (already in the game) | Tickets buy looks, never power. This keeps matches fair and gives a long-term goal. |

## Rules of thumb for future features

- **Every player should have something to do or care about every 10 seconds.**
- **Reward effort, not just winning.** Losers should leave with progress.
- **Keep luck and skill mixed.** Pure luck feels pointless, and pure skill means new players always lose to friends who play more. Party games need new players to win sometimes.
- **Small rewards from side activities.** Calls and awards should be fun, not the way you win.
- **Never let one person stall the table.** Timers and auto-picks everywhere online.
- **Cosmetics only for purchases.** Never sell or grind for power.

## Room for social features later

Friends lists, invites, better matchmaking and profiles aren't built yet. The pieces they need are in place:

- The profile already stores level, xp, streak, games and wins, which a friends list or profile card can show.
- The online code keeps matchmaking in one place (`Net.matchmake`), so it can later use level for skill-based matching or a friend code for private rooms.
- Emotes are sent through the same channel as other player data, so a friend "party" lobby can reuse them.
