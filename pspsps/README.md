# pspsps

A pixel-art cat that walks around your website and adds whimsy.

## What it does

The cat walks along the bottom of the page and climbs on images, buttons and headings. Visitors can drag her, or click her for a menu with Pet, Play, Wash, Annoy, Nap and Shoo. Shoo removes her and everything pspsps added to the page.

## How to add it

Give the file to the AI you build with, such as Claude, Cursor or Lovable, and paste this prompt.

```text
Add the attached file calico-pet.js to this project. Load it on every page with a script tag that has the defer attribute, placed just before the closing body tag. Do not change the file. It adds a small cat that walks along the bottom of the page.
```

## How I made it

Stella is my cat, and the screen version is modelled on her down to the pillow. ChatGPT drew her frame by frame, and Claude wrote the code that decides what she does with those frames.

| <img src="images/pspsps-real-stella.webp" alt="Stella, a white cat with calico patches and a striped tail, lying on a grey sofa with her eyes half closed." width="260"> | <img src="images/pspsps-first-poses.webp" alt="An early sheet of eight pixel-art poses of Stella, labelled Petting, Enough, Picked up, Knock cup, Scratch, Treat, Button and Letter." width="260"> | <img src="images/pspsps-annoy-frames.webp" alt="Six pixel-art frames of Stella sitting and reaching out with one paw. Her body stays the same and the paw moves." width="260"> |
|---|---|---|
| The real Stella | The first pose sheet | Six frames of one action |

My first attempt slid a single drawing across the page, which made her look cheap, more like a moving still image than a pet. A pet only reads as alive when its legs move, so every pose became its own short sequence of frames, in pixel art borrowed from the LucasArts games I love.

Her habits are the real ones. She naps on a blue velvet pillow, bats at a yellow fish she once tore off a play stick, and gives you a look when you pick her up.

## What kept her the same cat in every frame

An image model redraws the whole cat every time, so her patches moved between frames. These rules fixed most of it.

- The style block goes before every request, with a reference image attached.
- Each request asks for one pose.
- The pillow and the fish are drawn on their own, so they stay still.
- When her patches still shifted, Claude kept the body from the first frame and swapped only the head.
