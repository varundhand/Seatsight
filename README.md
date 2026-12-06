# SeatSight

A prototype that lets moviegoers see the view from a seat before they book it. It walks through the booking flow (ticket selection, then seat selection) and opens a 3D view of the auditorium from the chosen seat. Guests can switch seats from inside the 3D view.

The cinema, showtime, prices and sold seats are sample data. Auditorium dimensions are estimates.

## Run it locally

The page loads `trailer.mp4`, so serve the folder rather than opening the file directly:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

or `npx serve .`

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`.
3. The site appears at `https://<your-username>.github.io/<repo-name>/`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: booking screens, seat map, 3D view (Three.js r128 from cdnjs) |
| `trailer.mp4` | Film shown on the 3D screen |
| `poster.jpg` | Frame from the film, used as the header background |

## How it works

- **Auditorium data** – near the top of the script, `rowsSpec`, `SOLD`, `SOLD_M` and `HALL` describe the rows, seats, sold seats and screen size. The 2D map and the 3D hall are both generated from this data. In production this would come from a per-auditorium JSON file and a live seat-availability feed.
- **3D view** – Three.js builds the floor, steps, seats, audience and a curved screen from that data. The film plays as a video texture, and the room light follows the colour of the picture.
- **View metrics** – distance, horizontal viewing angle, upward tilt, off-centre angle and head clearance, combined into a 0–100 score (under "View details").

## Credits

*Big Buck Bunny* © Blender Foundation, [peach.blender.org](https://peach.blender.org/), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Keep this credit if you keep the clip.

Use your own trailer with the **Load your own** button, or replace `trailer.mp4`. Only use trailers you have the rights to show.
