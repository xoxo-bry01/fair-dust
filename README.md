# fairy dust ✨

tiny powdered yellow fairy dust, controlled by your hands.

my first whimsical project 💕

## how to run it
1. open `fairy-dust.html` in chrome
2. allow your camera
3. do the gestures below

## gestures
- **wave / open hand / fist** -> nothing. peace.
- **pinch** your thumb and index finger together -> write in dust (thin, linear, cute; it fades, it doesn't fly). both hands can write. un-pinch to cut the trail.
- **round your hands** together like you're forming a spell ball -> a big thick ball of dust forms in the middle and follows your hands. hold it and it charges up.
- **push your hands** at the camera (or thrust them up) while holding the ball -> shoot it. it flies up trailing dust and bursts into glints.
- **cup one hand** -> a little ball hovers over your palm

## tweak it
- colours are in the `COLOURS` list (yellow only. period.)
- `spawnWrite()` / `spawnBall()` control how much dust you get
- `orbit` controls how fast the ball swirls
- `decay` controls how long the dust lasts before it fades

made with mediapipe hand tracking + canvas particles
