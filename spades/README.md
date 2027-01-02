# Spades

**Status:** Live beta

A full Spades game for my community. Four people play from their own phones, and the big table goes up on stream for everybody else to watch. People waiting in line can watch on their own phone, from any player's seat.

![Every game opens with an intro card for each player, with their record and badges](shots/01-player-intro.jpg)

*Every game opens with an intro card for each player, with their record and badges*

## What I built

You scan a code or type one in, pick a seat and play. Your cards only show on your phone. The table on stream shows the books, the bids and the score.

![The deal goes around the table one card at a time](shots/02-the-deal.jpg)

*The deal goes around the table one card at a time*

![Bidding: I call how many books my hand is worth](shots/03-bidding.jpg)

*Bidding: I call how many books my hand is worth*

![A book in play, with my hand along the bottom](shots/04-trick-in-play.jpg)

*A book in play, with my hand along the bottom*

![The end of a hand: books made, points and the running score](shots/05-hand-score.jpg)

*The end of a hand: books made, points and the running score*

## The look

The table, the cards and the player pictures got a whole new design. Every card has big corners you can read when they overlap, and every king, queen, jack and joker has its own character. Players without a picture get a crown.

## On the phone

The phone tells you when it's your turn. You bid from it and you play your cards from it. The cards you can't play go dark, so you always follow suit. You bid what you want, and if your partner already bid, you see their number next to yours. While everybody is bidding, partners can talk with one tap, like "I got nothing" or "I'm going Nile", and the whole table sees it.

The game always shows sideways on a phone, even if you hold it upright or your rotation is locked, so the cards stay big enough to read and tap.

The cards land in the middle a little crooked, like somebody tossed them, and the card that takes the lead lands on top. Hit a power slam and the table shakes, harder each time. Chat is one slim bar, and new messages float over the table for a few seconds.

![The same moment on a player's phone](shots/06-phone-bidding.jpg)

*The same moment on a player's phone*

![A player's phone: their cards, the table and whose turn it is](shots/07-phone-hand.jpg)

*A player's phone: their cards, the table and whose turn it is*

## Home, lessons and levels

The game opens on a home screen with Play, the leaderboard, a shop and Learn to play. Nine short lessons take somebody from their first card to Jokers and Deuces.

![The home screen: play, the leaderboard, the shop and the lessons](shots/08-phone-home.png)

*The home screen: play, the leaderboard, the shop and the lessons*

Every player has a level, and the level is a card. You start at the 3 of Clubs and climb 52 cards to the Big Joker. There are ten kinds of badges, from bronze to platinum. Coins are free, have no cash value, and go to felts, gloves and frames in the shop.

## The bots

I had the bots rebuilt. They only know what a person in that seat could know. Over thousands of test games they won about 78% against the old ones with a standard deck. When somebody drops out, the bot that stands in plays a little like them.

## The deal

The dealer shuffles once or twice, somebody cuts the deck, and everybody sees it happen. The dealer can also deal one round face up, and nobody knows which round it will be. A gloved hand picks up every book.

## The leaderboard

It ranks how good you are, so playing the most games doesn't put you first. Win rate counts the most, then books a hand, how often you set the other team, bids you made and achievements.

## Keeping the table going without me

There's a line for the next players, and it goes in order: pairs, single players and me. If somebody's phone drops, a bot plays for them and the bot finishes the game if they don't come back. The next person in line comes up when the game is over, and partners come up together. I can also put somebody in a bot's seat in the middle of a game, and they sit down at the next hand. When you lose, you tap Play again or you just watch, so nobody loses a game they walked away from. There's also a chat with a filter on it, where you can @ somebody, and a vote to kick somebody who isn't playing right. I also have moderators, the Den Mother and the Den Fathers. They can change the rules and reset the table, so a game keeps going when I'm not there.

## Tools

A Node.js server that keeps every phone and the stream table in step, with HTML, CSS and JavaScript pages. I design it, direct it and test it with my community, and I build it with AI coding agents.

The players in these pictures are made up.

## What's new

- **January 2, 2027:** On the PC, the books you win now sit beside each player instead of running into the middle.
- **January 2, 2027:** I made Spades smoother on phones: moving the cards takes about half the work it did before.
- **January 1, 2027:** A new phone table: bigger cards that land loose in the middle, power slams that shake the table harder each time, and a slim chat that floats over the game.
- **January 1, 2027:** The big Spades update: a home screen, nine lessons, 52 levels, badges in four ranks, free coins with a shop, smarter bots, and a real shuffle and cut.
- **December 31, 2026:** I can now put somebody in a bot's seat in the middle of a game. They sit down when the next hand is dealt.

[Back to the showcase](../README.md)
