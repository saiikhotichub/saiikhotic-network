# Stream overlays

**Status:** Live

These go on top of the game while I'm live. I press one key on my desk and it plays.

## Messages

The frame, the banner and my character come in with whatever I need to say, and then they leave by themselves.

![One key press brings in the TV frame, the banner, my character and a message. On stream the background is transparent and the game shows through.](shots/01-message-join.png)

*One key press brings in the TV frame, the banner, my character and a message. On stream the background is transparent and the game shows through.*

![The same overlay with a different message. The words size themselves to fill the box.](shots/02-message-skips.png)

*The same overlay with a different message. The words size themselves to fill the box.*

## Motion explainers

I turned the messages into motion. The page draws them live, so there is no video file to swap when the words change.

![How to Join, moving.](shots/07-motion-join.gif)

*How to Join, moving.*

![How Skips work, moving.](shots/08-motion-skips.gif)

*How Skips work, moving.*

![Motion explainer: How to Join. The motion versions are built and tested, not on stream yet.](shots/03-motion-join.png)

*Motion explainer: How to Join. The motion versions are built and tested, not on stream yet.*

![Motion explainer: how Skips work, shown as three tiers.](shots/04-motion-skips.png)

*Motion explainer: how Skips work, shown as three tiers.*

![Motion explainer: How to Play, in three steps.](shots/05-motion-account.png)

*Motion explainer: How to Play, in three steps.*

![Motion explainer: Why Join the Line.](shots/06-motion-request.png)

*Motion explainer: Why Join the Line.*

## Credits

The show opens with credits and closes with credits. The ending ones thank every player who has an account.

![Opening credits, played from a key before the show starts.](shots/09-opening-credits.png)

*Opening credits, played from a key before the show starts.*

![Ending credits roll like a movie and thank every player by name. Made-up names here.](shots/10-ending-credits.png)

*Ending credits roll like a movie and thank every player by name. Made-up names here.*

![The last frame of the ending credits.](shots/11-ending-credits-logo.png)

*The last frame of the ending credits.*

## Leaderboards

The scores come from the games by themselves, so the leaderboard updates while people play.

![The leaderboard overlay. It refreshes itself during the show. Made-up players here.](shots/12-leaderboard-overlay.png)

*The leaderboard overlay. It refreshes itself during the show. Made-up players here.*

![Who’s hot tonight. Made-up players here.](shots/13-hot-tonight-overlay.png)

*Who’s hot tonight. Made-up players here.*

![The Wheel leaderboard overlay.](shots/14-wheel-leaderboard-overlay.png)

*The Wheel leaderboard overlay.*

![The live leaderboard page anybody can open during the show.](shots/15-leaderboard-page.jpg)

*The live leaderboard page anybody can open during the show.*

## Tools

HTML, CSS and JavaScript pages that load into Meld Studio, with a small function on Vercel that listens for the key. I design it, direct it and test it on my live shows, and I build it with AI coding agents.

These are on a plain dark background for the pictures. On stream the game shows through. The player names are made up.

## What's new

- **December 27, 2026:** The moving line at the bottom of the stream now has a black bar behind it, so the words are clear on any background.
- **December 25, 2026:** The teleprompter line now moves right to left and slower, so it's easy to read.
- **December 25, 2026:** Fixed the opening credits starting by themselves. A failed read now changes nothing on screen.
- **December 24, 2026:** A short How to play panel and a moving line at the bottom show how to join while the show keeps going.
- **December 14, 2026:** The show closes with ending credits that thank every player by name.

[Back to the showcase](../README.md)
