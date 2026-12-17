# ⚡ What Is Ionic Wind?

A 10-page interactive explorable explaining ionic wind (electrohydrodynamic flow)
from first principles — charges, electron flow in a circuit, corona discharge at
sharp points, ion drift, and the ion–neutral collisions that actually push the air —
guided by a mad-scientist Professor Newton who runs across the page pulling a title
banner on every page change.

**Pages:** 1) A fan with no blades? · 2) What is charge? · 3) Electrons on the move
(interactive circuit) · 4) Sharp points & corona · 5) Making ions out of air ·
6) Ions cross the gap (v = μE) · 7) The collision chamber · 8) Push air, get pushed
(F = Id/μ lifter) · 9) Virtual high-voltage lab · 10) Silent flight, limits & quiz.

Every page has a hands-on demo: power switches, voltage/gap/humidity sliders,
polarity reversal, slow motion, live readouts (wind speed, corona current, thrust),
and a spark trip if you shrink the gap too far at high voltage.

## Built with

- Plain **HTML + CSS + JavaScript** in a single `index.html`, no frameworks,
  no libraries, no build step, no image files.
- Design: a full **Hallmark** redesign in its Paste-up theme (kraft board,
  toner ink, one fluorescent sheet, hard ink offsets). Type is League Gothic
  and Newsreader from Google Fonts (both open-licensed, OFL), with Impact and
  Georgia fallbacks so it still runs offline.
- Professor Newton is a **hand-coded SVG** (wig, goggles, waistcoat, apple);
  all demos are **Canvas** particle simulations.
- Works offline by opening the file; deploys anywhere static files are served.

## How to run

Open `index.html` in any modern browser. That's it.

To publish (for a public play link):

- **GitHub Pages:** push this folder to a public repo → Settings → Pages →
  deploy from the `main` branch root.
- **Vercel/Netlify:** import the repo; no build command, output directory = root.

## How the simulations work (teaching models)

- Ion mobility μ ≈ 2×10⁻⁴ m²/(V s); drift speed `v = μE`, `E ≈ V/gap`.
- Thrust `F = I·d/μ` (corona current × gap ÷ mobility).
- Corona onset and current curves are simplified/illustrative, tuned so the
  thresholds and trade-offs feel right — this is an explainer, not a design tool.
- Page 7 is a real (tiny) particle simulation: ions are accelerated by the field,
  collide with neutral molecules, hand over momentum, and re-accelerate. The wind
  you see is the neutrals' shared drift emerging from those collisions.

⚠️ Real ionic-wind devices use tens of thousands of volts. Don't build one at
home without expert supervision — play with the virtual lab on page 9 instead.

## Credits & honesty note

- No external code, libraries, images, or audio are used. Fonts: League Gothic
  and Newsreader via Google Fonts (SIL Open Font License).
- Structure and code were developed with AI assistance (Muse) and then tested
  end-to-end in a browser; the physics was checked against standard references
  on electrohydrodynamic thrust (e.g. F = Id/μ, ion mobility in air, MIT's 2018
  solid-state ion-propelled flight: 5 m wingspan, 2.45 kg, 60 m).
- Further reading: https://en.wikipedia.org/wiki/Ion-propelled_aircraft

## Make it yours (before submitting anywhere)

Ideas to personalise and learn from the code — the script is commented page by page
(search for `PAGE 1`, `PAGE 2`, …):

1. Recolour Newton / change his speech lines (`data-speech` on each page).
2. Tune the collision chamber: ion count, momentum-transfer fraction (`give`).
3. Add an 11th page (e.g. St. Elmo's fire, or electrostatic precipitators).
4. Change the lab model: onset voltage formula, ozone behaviour, spark threshold.

## License

MIT — see `LICENSE`.

### Page 10 photographs

Resized copies, credited on the page as well:

- `images/lifter.jpg` — "Static Electricity Team Lifter 2" by Ndelaney9295, CC BY-SA 3.0, via Wikimedia Commons: https://commons.wikimedia.org/wiki/File:Static_Electricity_Team_Lifter_2.jpg
- `images/heatsink.jpg` — "Aluminium heatsink, 76x50mm cross-section 01" by Retired electrician, CC0, via Wikimedia Commons: https://commons.wikimedia.org/wiki/File:Aluminium_heatsink,_76x50mm_cross-section_01.jpg
- `images/purifier.jpg` — Panasonic air purifier filter by Dinkun Chen, CC BY-SA 4.0, via Wikimedia Commons: https://commons.wikimedia.org/wiki/File:Panasonic_AIR_PURIFIER_FILTER_FOR_Panasonic_F-ZXFP35C,_F-ZXFP35X,_F-ZXFP35W_AIR_PURIFIER.jpg
- `images/corona.jpg` — "Corona discharge, a 15000 volt corona discharge from the tip of a pin" by Sarah Cartwright, CC BY-SA 2.0, via Wikimedia Commons: https://commons.wikimedia.org/wiki/File:Corona_discharge_-_A_15000_volt_corona_discharge_from_the_tip_of_a_pin.jpg
