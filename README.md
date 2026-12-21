# Walk-in websites

Six websites you walk into: a bakery, a gym, a haunted gallery, a Japanese tea house, a barbershop and an alpine tower. Your customers stop scrolling past photos and start walking into your place.

Each one is a single HTML file with its pictures, its films and the prompt that builds it. Free and open source.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://motionsites.ai/design/bakery-tour"><img src="docs/bakery-tour.jpg" alt="Bakery Tour: an isometric cutaway of a Paris bakery with a counter, ovens and switches"></a>
<h3>Bakery Tour</h3>
Walk through a Paris bakery in 3D. Flip the light and oven switches, follow the minimap and fill a croissant box.<br><br>
<a href="https://motionsites.ai/design/bakery-tour">See it live</a> · <a href="https://github.com/Motionsites-AI/bakery-tour">Code</a> · <a href="https://github.com/Motionsites-AI/bakery-tour/blob/main/PROMPT.md">Prompt</a>
</td>
<td width="50%" valign="top">
<a href="https://motionsites.ai/design/gym-flythrough"><img src="docs/gym-flythrough.jpg" alt="Gym Flythrough: a dark copper gym aisle with a timber ceiling and copper strip lights"></a>
<h3>Gym Flythrough</h3>
Scrolling flies a camera down the gym floor, past the plan cards and up to an overhead view of the whole gym.<br><br>
<a href="https://motionsites.ai/design/gym-flythrough">See it live</a> · <a href="https://github.com/Motionsites-AI/gym-flythrough">Code</a> · <a href="https://github.com/Motionsites-AI/gym-flythrough/blob/main/PROMPT.md">Prompt</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://motionsites.ai/design/print-gallery"><img src="docs/ghost-gallery.jpg" alt="Ghost Gallery: a curved candle-lit gallery hall of ghost paintings"></a>
<h3>Ghost Gallery</h3>
Walk a curved, candle-lit hall of ghost paintings. Open a print, pick its options and add it to the bag.<br><br>
<a href="https://motionsites.ai/design/print-gallery">See it live</a> · <a href="https://github.com/Motionsites-AI/ghost-gallery">Code</a> · <a href="https://github.com/Motionsites-AI/ghost-gallery/blob/main/PROMPT.md">Prompt</a>
</td>
<td width="50%" valign="top">
<a href="https://motionsites.ai/design/tea-house"><img src="docs/chaverse-tea-house.jpg" alt="Chaverse Tea House: a bowl of matcha in front of a gold sun, red sky and ink mountains"></a>
<h3>Chaverse Tea House</h3>
A short film walks down a lantern-lit lane into a Japanese tea house, then six teas switch with an ink-brush sweep.<br><br>
<a href="https://motionsites.ai/design/tea-house">See it live</a> · <a href="https://github.com/Motionsites-AI/chaverse-tea-house">Code</a> · <a href="https://github.com/Motionsites-AI/chaverse-tea-house/blob/main/PROMPT.md">Prompt</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://motionsites.ai/design/barbershop-walk-in"><img src="docs/barbershop-walk-in.jpg" alt="Barbershop Walk-In: the night street front of a barbershop with open brass doors"></a>
<h3>Barbershop Walk-In</h3>
Scrolling walks you from the night street, through the brass doors and down the aisle to the barber's chair.<br><br>
<a href="https://motionsites.ai/design/barbershop-walk-in">See it live</a> · <a href="https://github.com/Motionsites-AI/barbershop-walk-in">Code</a> · <a href="https://github.com/Motionsites-AI/barbershop-walk-in/blob/main/PROMPT.md">Prompt</a>
</td>
<td width="50%" valign="top">
<a href="https://motionsites.ai/design/alpine-tower-ride"><img src="docs/alpine-tower-ride.jpg" alt="Alpine Tower Ride: a slim glass-and-timber tower at dusk among snowy pines"></a>
<h3>Alpine Tower Ride</h3>
Scrolling rides the elevator of an alpine tower, from the lobby to the penthouse and the rooftop pool.<br><br>
<a href="https://motionsites.ai/design/alpine-tower-ride">See it live</a> · <a href="https://github.com/Motionsites-AI/alpine-tower-ride">Code</a> · <a href="https://github.com/Motionsites-AI/alpine-tower-ride/blob/main/PROMPT.md">Prompt</a>
</td>
</tr>
</table>

## Run one

Pick a site above, open its **Code** link and follow the three lines in its README. For example:

```bash
git clone https://github.com/Motionsites-AI/bakery-tour.git
cd bakery-tour
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Build your own with an agent

Open Claude Code, Codex, Cursor or any coding agent in an empty folder, pick a site and say:

> Read https://github.com/Motionsites-AI/bakery-tour/blob/main/PROMPT.md and follow it.

Swap in your own place, your own pictures and your own film, and you get the same walk-in for your business. Each site's **Prompt** link above is the file to point your agent at.

## All six repositories

| Site | Repository |
|---|---|
| Bakery Tour | [Motionsites-AI/bakery-tour](https://github.com/Motionsites-AI/bakery-tour) |
| Gym Flythrough | [Motionsites-AI/gym-flythrough](https://github.com/Motionsites-AI/gym-flythrough) |
| Ghost Gallery | [Motionsites-AI/ghost-gallery](https://github.com/Motionsites-AI/ghost-gallery) |
| Chaverse Tea House | [Motionsites-AI/chaverse-tea-house](https://github.com/Motionsites-AI/chaverse-tea-house) |
| Barbershop Walk-In | [Motionsites-AI/barbershop-walk-in](https://github.com/Motionsites-AI/barbershop-walk-in) |
| Alpine Tower Ride | [Motionsites-AI/alpine-tower-ride](https://github.com/Motionsites-AI/alpine-tower-ride) |

## More like this

These are six of 1,000+ prompts, 3D sites and templates on [MotionSites](https://motionsites.ai).

## License

MIT, code and pictures included. Each site carries its own copy of the license.
