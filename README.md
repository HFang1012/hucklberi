<!-- Everything under .github/readme/ is generated: animated SVGs themed on index.html, each carrying its own Nunito subset. -->

<div align="center">

<a href="https://hfang1012.github.io/hucklberi/">
  <img src=".github/readme/hero.svg" width="880" alt="hucklberi: Hai! Call me hucklberi or hf! I like coding websites, apps, and video games! I build with my team Empty Console and love making small fun tools.">
</a>

<a href="https://github.com/HFang1012?tab=repositories"><img src=".github/readme/like-coding.svg" height="44" alt="Coding"></a>
<a href="https://hfang1012.github.io/hucklberi/"><img src=".github/readme/like-music.svg" height="44" alt="Music"></a>
<a href="https://hf-ang.itch.io/"><img src=".github/readme/like-gamedev.svg" height="44" alt="Game dev"></a>
<a href="https://hf-ang.itch.io/"><img src=".github/readme/like-gaming.svg" height="44" alt="Gaming"></a>

<details>
<summary><b>🔄 Click me to flip!</b> &nbsp;There's a bit more of me on the back</summary>
<br>
<a href="https://hfang1012.github.io/hucklberi/"><img src=".github/readme/back.svg" width="880" alt="A bit more of me! I'm an introvert... I like working with other people! And I like mental health too!!! Drawing by Ryn."></a>
</details>

<br>

<img src=".github/readme/heading-make.svg" height="54" alt="Things I make">

<sub>Tap one for a closer look</sub>

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://hfang1012.github.io/Pane-Mac/"><img src=".github/readme/tile-pane.svg" width="272" alt="Pane: Small tools for your Mac"></a>
<details>
<summary><b>Closer look</b></summary>
<a href="https://hfang1012.github.io/Pane-Mac/"><img src=".github/readme/pop-pane.svg" width="400" alt="Pane, a Mac app. Five small tools for your Mac, each a shortcut away. Runs on Macs with Apple silicon. Free and open source."></a>
</details>
</td>
<td align="center" valign="top" width="33%">
<a href="https://www.emptyconsole.com/"><img src=".github/readme/tile-empty-console.svg" width="272" alt="Empty Console: The team I build with"></a>
<details>
<summary><b>Closer look</b></summary>
<a href="https://www.emptyconsole.com/"><img src=".github/readme/pop-empty-console.svg" width="400" alt="Empty Console, my team. Four of us making projects together: emey, shyguy, automagicle, and me. Projects: Student Atlas, Hestia."></a>
</details>
</td>
<td align="center" valign="top" width="33%">
<a href="https://hf-ang.itch.io/"><img src=".github/readme/tile-itch.svg" width="272" alt="itch.io: My games and jams"></a>
<details>
<summary><b>Closer look</b></summary>
<a href="https://hf-ang.itch.io/"><img src=".github/readme/pop-itch.svg" width="400" alt="HF_ang on itch.io. Metroidvanias, platformers, and puzzles, mostly from game jams. Latest: Switch-Blade."></a>
</details>
</td>
</tr>
</table>

<br>

<img src=".github/readme/heading-hai.svg" height="54" alt="Say hai!">

<sub>Hover a box and hit the copy button, just like on the site</sub>

</div>

**Discord**

```text
basicallyahucklberi
```

**Email**

```text
hfanggamedev@gmail.com
```

**GitHub** → [@HFang1012](https://github.com/HFang1012)

<br>

<div align="center">
<img src=".github/readme/heading-code.svg" height="54" alt="Peek at the code">
<br><br>
<img src=".github/readme/console.svg" width="880" alt="A terminal: whoami says hucklberi (hf); ls shows Pane, Empty Console, and itch.io; likes are coding, music, game dev, and gaming.">
</div>

The whole site is one hand-written [`index.html`](index.html): no framework, no build step.

<details>
<summary><b>🎴 The flip card</b>: a two-sided object turning on Y</summary>

The card has a front face and a back face, each with `backface-visibility: hidden`. The script swaps their `visibility` at the exact moment the card is edge-on, because Safari can leak animated children through the back face otherwise.

```css
.card         { transform-style: preserve-3d; }
.card.flipped { transform: rotateY(180deg); }
.back         { transform: rotateY(180deg); }
```
</details>

<details>
<summary><b>🫧 The bounce</b>: one spring curve, everywhere</summary>

Every hop, pop and wiggle shares a single spring written with CSS `linear()`, so the whole page moves with one personality:

```css
--bouncy: linear(0, 0.055, 0.192, 0.373, 0.565, 0.745, 0.898, 1.016,
                 1.098, 1.144, 1.162, 1.158, 1.138, 1.11, 1.079, ... 1);
```
</details>

<details>
<summary><b>⭐ The sky</b>: a canvas of rounded shapes you can poke</summary>

A dotted grid drifts underneath while a `<canvas>` floats stars, rings, pluses and squares upward. Your cursor nudges them aside, a click knocks them outward and scatters new stars, and each *like* key sends a wave of its own colour into the sky.
</details>

<details>
<summary><b>🧱 Chunky keys</b>: shadows, not borders</summary>

Buttons get their thickness from a hard, zero-blur `box-shadow` "lip". Hovering lifts the key and grows the lip; pressing sinks it onto the lip:

```css
.like        { box-shadow: 0 4px 0 var(--c-lip); }
.like:hover  { translate: 0 -2px; box-shadow: 0 6px 0 var(--c-lip); }
.like:active { translate: 0 3px;  box-shadow: 0 1px 0 var(--c-lip); }
```
</details>

<details>
<summary><b>🚀 Run it yourself</b></summary>

```bash
git clone https://github.com/HFang1012/hucklberi.git
cd hucklberi
python3 -m http.server 5178
```

Then open <http://localhost:5178>. Every push to `main` deploys to GitHub Pages through [`.github/workflows/pages.yml`](.github/workflows/pages.yml).
</details>

<br>

<div align="center">
<a href="https://hfang1012.github.io/hucklberi/"><img src=".github/readme/footer.svg" width="880" alt="Click anywhere in the sky to make stars, on hucklberi's website"></a>

<sub>Made with lots of bounce by hucklberi · drawing on the back by Ryn 💙</sub>
</div>
