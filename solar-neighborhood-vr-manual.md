# Solar neighborhood VR manual

I've built the VR version as a single HTML file, solar-neighborhood-vr.html (about 500 KB). I couldn't run it on a headset or in a browser here, so it is untested. The bundling step succeeded and nothing in the file loads from the network.

I based it on your working example: the same three.js version (0.170), the same standard "Enter VR" button, and the same render loop. I bundled it so your son doesn't need an internet connection or an import map. If the "Enter VR" button behaves differently from your test file on the Frame, that's the first thing to compare.

What you see

You stand inside the neighborhood, with the Sun about 1.5 m ahead. The galactic plane is a horizontal disc around you, with the galactic center straight ahead. The scene has the same content as the web page:

Stars: the same stars, with height lines to the plane.
Reference lines: distance rings and the amber ecliptic line.
Motion: star trajectories and the three interstellar objects.

The scale is 1 ly ≈ 8 cm. Names and distances appear next to the nearer stars. A small panel on a "table" in front of you shows the year, speed and a time bar.

Controls (all on the controllers)

Trigger: play/pause. Time starts playing by itself, so the scene is alive even if the controls don't respond.
Grip: hold it to grab the whole neighborhood and move or turn it.
Thumbstick left/right: scrub time backward or forward.
Thumbstick up/down: make the neighborhood larger or smaller.
A or X: cycle the speed (1,000 to 50,000 years per second).
B or Y: cycle labels between near, all and off.

The button numbers follow the standard XR layout. If the Frame's controllers map differently, the trigger and grip should still work, but the stick and A/B buttons might not.

Getting it to your son: send him the file, or host it on a static site such as GitHub Pages and give him the link. WebXR needs a secure context, which HTTPS or a local file normally provides. I'd use hosting if opening the file directly doesn't work. I didn't publish it as a claude.ai page because I don't know whether that hosting allows immersive sessions.

I left out the camera-fade mode and the timeline toggles, to keep it simple and robust. Once he has tried it, send me what he sees and I'll fix whatever misbehaves.