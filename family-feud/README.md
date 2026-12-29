# Family Feud-style game

**Status:** Live

This is the staple of my live show on TikTok. It's a fan-made, Family Feud-style game I designed for stream, with two teams of viewers playing while I host. It has no connection to the TV show.

![The title card that opens the show](shots/01-title-card.png)

*The title card that opens the show*

## What I built

I built the TV board that goes on stream and the host panel I run it from. The board is what everybody sees. The panel is only for me, and it has the answers, the strikes, the scores and the players on one screen.

I design it, direct it and test it on my live shows, and I build it with AI coding agents.

## How a match works

The team picks an answer and I hit it on my panel. It flips over on the board, and the points go in the bank.

![Round 1 opens: the question, a seven-answer board and both teams at zero](shots/02-face-off-board.png)

*Round 1 opens: the question, a seven-answer board and both teams at zero*

![Answers flip over one at a time and the bank adds up as they land](shots/03-answers-revealed.png)

*Answers flip over one at a time and the bank adds up as they land*

A wrong answer is a strike. After three, the other team gets one chance to steal.

![A wrong answer slams an X across the board](shots/04-strike.png)

*A wrong answer slams an X across the board*

![Three strikes and the other team gets a chance to steal](shots/05-three-strikes.png)

*Three strikes and the other team gets a chance to steal*

![The steal card, with a ten-second clock](shots/06-steal.png)

*The steal card, with a ten-second clock*

![The steal lands and Team Orbit banks the round](shots/07-steal-lands.png)

*The steal lands and Team Orbit banks the round*

Round 1 has seven answers, round 2 has six and counts double, and round 3 has five and counts triple. The first team to 300 takes the match, in any round. Clear the whole board and the host sends out the brooms for a clean sweep.

![Round 2 is worth double, and the strip shows what is still up for grabs](shots/08-round-two-double.png)

*Round 2 is worth double, and the strip shows what is still up for grabs*

![Round 3 is banked at triple points and nobody has 300, so sudden death is next](shots/09-round-three-scores.png)

*Round 3 is banked at triple points and nobody has 300, so sudden death is next*

If nobody makes it to 300 after round 3, it goes to sudden death.

![Nobody at 300 after three rounds, so it goes to sudden death](shots/10-sudden-death.png)

*Nobody at 300 after three rounds, so it goes to sudden death*

![The sudden death board: five answers, triple points](shots/11-sudden-death-board.png)

*The sudden death board: five answers, triple points*

![The winner screen, with confetti for the team that took the match](shots/12-team-wins.jpg)

*The winner screen, with confetti for the team that took the match*

Each team is a family, named after its head player. The family that wins stays up for the next match, and when a team scores, its score box gets big and counts up.

Every answer goes to the player who gave it, live. The leaderboard keeps points per game, points per answer, steals, showdowns won and the best family.

The losing team gets served cheesecake.

![The losing team gets served cheesecake](shots/13-cheesecake.jpg)

*The losing team gets served cheesecake*

## Fast Money

Two players, five questions each, and they need 200 points together. When player two comes up, the first player's answers stay covered.

![Fast Money: five quick answers against the clock](shots/14-fast-money.jpg)

*Fast Money: five quick answers against the clock*

![Player two is up, with player one's answers covered](shots/15-fast-money-player-two.jpg)

*Player two is up, with player one's answers covered*

![Past 200 points, and the board hands out a prize](shots/16-fast-money-win.jpg)

*Past 200 points, and the board hands out a prize*

I score each answer with one tap on its survey rank, so I can keep up with a fast player.

![How I score Fast Money: each answer gets its survey rank with one tap](shots/18-fast-money-ranks.png)

*How I score Fast Money: each answer gets its survey rank with one tap*

## Running the show

Player points are saved after every game. They go into a leaderboard that ranks players by points per game, and you can see that in the [companion app](../companion-app/README.md).

![The host panel: players, answer key, strikes and scores, all on one screen](shots/17-host-panel.png)

*The host panel: players, answer key, strikes and scores, all on one screen*

There's also a vertical version, because TikTok LIVE is watched on a phone.

![The same board in a vertical 1080x1920 frame for TikTok LIVE](shots/19-vertical-layout.png)

*The same board in a vertical 1080x1920 frame for TikTok LIVE*

## Tools

HTML, CSS and JavaScript in the browser, with no server needed. Question packs load from an Excel file. The board goes into my streaming software.

The teams and scores in these pictures are made up.

## What's new

- **December 28, 2026:** Host picks the two Fast Money players and who goes first, and taps who said the steal. Assists count now.
- **December 27, 2026:** Every answer counts for the player who gave it, steals and showdowns are tracked, and the leaderboard goes by points per answer.
- **December 26, 2026:** The host can call a clean sweep at any time, clear a team's names in one press, and the first team to 300 wins right away, in any round.
- **December 26, 2026:** Teams are families now, named after their head player. The winning family stays up, and the score gets big and counts up when a team scores.
- **December 23, 2026:** Each new match counts on the leaderboard by itself.

[Back to the showcase](../README.md)
