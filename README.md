<p align="center">
  <img src="assets/happy-christmas.svg" alt="Happy Christmas from Snowbell" width="100%">
</p>

# Snowbell

*a cozy little Christmas tree that lives in your browser*



Snowbell is a warm, hand-made holiday animation. A little 3D Christmas tree made
entirely out of characters slowly spins to life — lights garland their way up, ornaments
pop into place, gifts drop and bounce open with a puff of confetti, and a golden star
bursts into soft rays over gently falling snow.

No frameworks, no fuss — just a quiet snowy window you can leave open while you sip
something warm.

## A peek at what it does

- character-drawn 3D tree that rotates gently, forever
- a twinkling garland of lights and drifting rainbow bulbs
- ornaments that pop, and wrapped gifts that drop and spring open
- a golden star that spins in and throws off a burst of light
- soft snowfall and a slow breathing glow
- your own music, looping quietly in the background

## Make it run

```bash
npm install
npm run dev
```

Then open the local link Vite gives you and click once (browsers are shy about
autoplay — the first click wakes the music).

To make a build:

```bash
npm run build
npm run preview
```

## Add your own music

Drop any audio file into the `music/` folder — `mp3`, `mp4`, `ogg`, `wav`, `m4a`,
or `webm`. Snowbell finds it automatically and loops it softly.

```
music/
  x-mas.mp3
```

## Little controls

| action            | what happens                     |
| ----------------- | -------------------------------- |
| click / tap       | start over from the beginning    |
| `Space`           | pause / play the animation       |
| `R`               | restart the animation            |
| `M`               | mute / unmute the music          |

## Made with

HTML5 canvas, vanilla JavaScript, a little math, and Vite. Typeset in JetBrains Mono.

## License

MIT — take it, remix it, hang it on your own tree.

---

*Made with love. Happy Christmas.*
