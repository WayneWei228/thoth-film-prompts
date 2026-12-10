# Thoth launch film v3 "Working as one": key scene prompts for Nano Banana 3

Source: story3.py / places.py in ~/code/thoth-launch-film and storyboard stage_12_v3_storyboard.jpg.
Story: a student writing a thesis uses six computers over two days. Day 1, every computer starts from zero.
Then `thoth connect` links all six. Day 2, one request is split across the computers and done while the student is out.
No people in any shot.

## Shared style (append to every prompt)

Photorealistic cinematic still, 16:9, shot on a full-frame cinema camera, shallow depth of field, soft film grain,
gentle bloom on light sources, physically accurate lighting, no people, no hands, no logos or brand names on hardware.
Computer screens show a dark charcoal terminal window (#1e1e1e) with three small red/yellow/green dots top-left,
a tiny grey device name centred in the title bar, and large monospace text (JetBrains Mono style):
user lines start with "> " in off-white, errors in soft coral red, success lines start with a green check in mint green,
arrows "→" / "←" in warm amber. Text must be sharp, correctly spelled and readable.

---

## 01 Server room, 3:12 AM (S1/S2)

Wide shot down the cold aisle of a dark university server room at 3 AM. Two rows of tall black 42U racks on both sides,
thousands of tiny green and blue status LEDs blinking, yellow fibre raceways and black cable ladders overhead, white
raised-floor tiles reflecting the LEDs, a green EXIT sign glowing over a closed door at the far end. Ceiling lights at
25%, cold blue ambience. On one rack a pull-out console screen glows, titled "server room 01", showing:
"03:11  experiment 42" / "run 50 / 50" / "✓ finished" / "accuracy 94.2%". Empty, silent, nobody there to see it.

## 02 Home desk, morning: the weak laptop (H1/H2)

Close-up of an open silver laptop on a warm walnut desk by a bright window at 8:10 AM, a notebook, a white coffee mug,
a small potted plant, soft morning light. The laptop screen, titled "my laptop", reads:
"> did my server experiment finish?" / (red) "I can't reach the server." / "> then run it here" /
(red) "Estimated time: 41 hours". Calm room, slightly frustrating mood.

## 03 Research-group office: the advisor's note (O1/O2)

Bright open-plan university office at 10:30 AM, white benching desks, black mesh task chairs, LED ceiling panels,
a glass wall onto the city. Close on one 24-inch monitor at the near desk, a pink sticky note on its bezel reading
"tell it AGAIN", yellow and blue sticky notes on the desk. Screen titled "office desktop":
"> Prof. Lin wants a significance test" / (red) "On what? I don't have your results."

## 04 School computer lab (A1/A2)

Large school computer lab at 2:15 PM, rows of identical white desks with black monitors and blue plastic stacking
chairs, a wall of windows onto a green lawn, a whiteboard at the front, fluorescent troffers. Push in on one monitor
in the second row, titled "lab PC 17": "> run the significance test" / (red) "Which results? I can't see them."

## 05 Library at night: a few public computers (L1/L2)

Night reading room of an old university library, walls of bookshelves in warm wood, tall dark windows, long reading
tables lit by green brass banker's lamps, empty chairs. Only three public computers on the near table; a USB stick
lies beside the keyboard. Screen titled "library PC":
"> add these 3 papers to my thesis" / (red) "I can't see your thesis." / "It's on another computer."
Warm amber light, deep shadows.

## 06 Home PC at night: idle power (N1/N2)

A home desk at 10:20 PM in a dark room: a large monitor on a silver stand, a tall black PC tower with a thin white
light strip, a purple-violet LED strip behind the desk washing the wall, a mechanical keyboard, a mouse, a dark blue
mug, a few books. Screen titled "home PC": "> plot the server results" / (red) "I can't see the server."

## 07 "Let me explain again." (M1-M5 montage frame)

Four-panel grid of the same moment on four different screens: lab monitor (cool daylight), office monitor with the
pink "tell it AGAIN" note, library monitor (warm lamp light), home PC monitor (purple backlight). Each screen shows
only "> Let me explain again." with a block cursor. Fifth, larger panel at the bottom: the laptop on the walnut desk,
"> Let me explain again." / "> My thesis is about" with the cursor stopped mid-sentence. Tired, repetitive mood.

## 08 thoth connect (T1) — the turning point

Close-up of the laptop screen at night, titled "my laptop", warm desk light, slight low angle:
"> thoth connect" followed by a list with green dots — "my laptop", "home PC", "office desktop", "lab PC 17",
"library PC", "server room 01" — each with "connected" in mint green aligned on the right.
A subtle glow from the screen on the desk surface. Feeling of a quiet moment of relief.

## 09 The city at night: six places linked (T2) — hero image

Aerial night view of a dense city, millions of warm windows like scattered gold, slight tilt-shift. Six locations
glow brighter, each with a small clean white label: "my laptop", "home PC", "office desktop", "lab PC 17",
"library PC", "server room 01" (labels well separated, none overlapping or cropped). Arcs of bright white-gold light
rise from "my laptop" and connect to the other five, like a constellation drawn over the city. Dark navy sky,
cinematic, awe.

## 10 The server room wakes (W1)

Same server aisle as scene 01, but a wave of brighter blue-green light is rolling down the racks from near to far,
LEDs flaring as it passes, motion feel. The console screen reads "✓ connected" / "6 computers, one team".

## 11 Next morning: split it up (D2)

The laptop on the walnut desk, bright morning light. Screen: "> do what Prof. Lin asked" / "Splitting it up:" /
amber arrows "→ server: 2 more runs" / "→ lab PC: significance test" / "→ home PC: papers, figure 4" /
"→ office: update the draft". Optimistic.

## 12 Home PC working in an empty sunny room (R4) — key emotional shot

The same home desk as scene 06, now in daytime: sunlight across the desk and floor, dust in the air, the chair pushed
back, nobody home. The monitor is awake by itself, purple light strip faint in the daylight. Screen titled "home PC":
"← library PC" / "summarise 3 papers" / "✓ done" / "← server room 01" / "draw figure 4" / "✓ Sent to my laptop."
Peaceful: the computer works while you are out.

## 13 Day 2 relays (R1/R2/R5 triptych)

Triptych of three screens, each titled with its device name, each first line "← my laptop" in amber:
left, server console among blinking racks: "2 more runs" / "✓ 94.1%  94.3%  confirmed";
middle, lab monitor in a daylit lab: "significance test" / "✓ p < 0.01. Sent back.";
right, office monitor with the pink sticky note: "apply Prof. Lin's notes" / "✓ Draft updated."

## 14 Evening: while you were out (E1/E2)

Home desk by the window at 9:00 PM, city lights outside, a black dome desk lamp casting a warm pool of light, the
laptop open. Screen: "While you were out:" / "✓ 2 more runs · server" / "✓ p < 0.01 · lab PC" /
"✓ 3 papers, figure 4 · home PC" / "✓ draft updated · office". Warm, satisfied, quiet.

## 15 End card (END)

Minimal off-white background with soft paper texture. Centred app icon: a rounded white square with a thin dark
outline, a vertical divider, three dots (red, yellow, green) stacked on the left, a short blue rounded bar at bottom
right. Below it, elegant serif wordmark "Thoth", then "Every computer you use, *working as one.*" with the last
three words in italic serif, then small sans-serif "One memory for Claude Code and Codex, on every device you use."
and "thoth.build". Lots of negative space.
