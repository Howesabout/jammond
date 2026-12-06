# Jammond

A spinet tonewheel organ in the spirit of the 1960s Hammond M-102. It runs in Chrome (or any modern browser) using the Web Audio API. Everything is one file, `index.html`, with no samples or build step. It's a sister project to [Jamotron](https://github.com/Howesabout/jamotron) and [Jamogan](https://github.com/Howesabout/jamogan).

Open `index.html` in Chrome, click **Click Start to spin up the tone wheels**, and play.

## Features

- 91 tone wheels, always turning, tuned from the real gear ratios (so slightly off equal temperament), with foldback at the top and bottom. A "Wheel leakage" switch (off by default) adds the faint hum of every wheel leaking into the output. The wheels spin up from a standstill when you start.
- Two 44-note manuals (upper F3–C7, lower F2–C6) and a 13-note pedalboard, as on the M-100 series spinets
- Nine drawbars for each manual (16′ to 1′), dragged down like the real ones or set from the keyboard, with the registration code shown underneath
- Touch percussion on the upper manual: on, soft, fast and third, single-triggered, and borrowing the 1′ drawbar
- Scanner-style vibrato and chorus (V1–V3, C1–C3) switchable per manual
- Key click, tube-style drive, spring reverb, swell pedal, pedal volume, and an optional rotary speaker with slow and fast speeds that speed up and slow down gradually
- A power switch: off releases every key, lets the tone wheels coast down and then silences the page completely (no hum), and on spins them back up
- Six preset keys (`1`–`6`): Mellow, Jazz, Rock, Ballad, Bright and Full
- A **WSP** button at the top of the control panel (or key `7`) for the "A Whiter Shade of Pale" sound. It uses Matthew Fisher's registration as he described it to Larry Pennisi in 2003: upper 68 8600 000 with percussion on, soft, slow and second harmonic. It adds Pennisi's estimate for the lower manual (about 00 4430 000), no vibrato, a slow rotary speaker and plenty of reverb ([source](https://procolharum.com/awsop_reg-cerdes.htm)).
- Mouse and multi-touch play, computer keyboard (`A`–`'` white keys, `W E T Y U O P` black keys, `Z`/`X` octave, `M` swap manual, `R` rotary), and Web MIDI: channel 1 upper, 2 lower, 3 pedals; CC 7/11 swell; the mod wheel switches the rotary speed

## Accuracy notes

The manual and pedal counts, the drawbars, touch percussion, vibrato/chorus and spring reverb follow published descriptions of the M-100 series. Exact details such as preset voicings and tab labels aren't well documented, so those follow standard tonewheel-organ practice. The M-102 had no rotary speaker of its own; one was often plugged in, so it's an option here.
