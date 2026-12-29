# Ask the Choynak

The Uzbekistan quiz with tea and snow: Tashkent, Samarkand, skiing at Amirsoy, food and manners, and the Silk Road.

**Play: https://tmartin0627-ship-it.github.io/ask-the-choynak/**

- **A phone each:** one person opens a table with a word, up to seven others open the same page and type that word to join. The phone that opened the table runs the game, so keep the page open there.
- **Who knew what?** At the end, or any time from the menu, see every question with the right answer and who got it.
- **One screen:** 2 to 6 people around one device.

## How it works

Everything is in `index.html`; there is no build step and nothing to install.

In online games the players' devices exchange messages through free public MQTT services (Eclipse, shiftr.io, EMQX, HiveMQ, Mosquitto). Messages are encrypted in the browser with a key made from the table word. The word is a way to find each other, not strong security: anyone who knows or guesses it can join, so don't type anything private as your name. These services come without any guarantee of availability.

## Credits

- Map: [Natural Earth](https://www.naturalearthdata.com/), public domain
- Typefaces: Rakkas (Zeynep Akay) and Hanken Grotesk (Hanken Design Co.), SIL Open Font License
- Question sources are named under the answers in the game

A family game, not an official site of any place or resort in it.
