# A Cinematic Car Animation Without a Video Model

> Thirty-five seconds of rally cars on two real Japanese mountain roads, rendered by about 6,000 lines of three.js, Python and Blender code that Claude Code wrote in one evening. No video model drew a pixel. How it works, and the one bug the agent's own checks missed.

- Author: Kunal Kushwaha (https://kunalkushwaha.github.io/about/)
- Published: 2026-12-19
- Tags: agents, Claude Code, three.js, WebGPU, rendering, video, building
- Canonical: https://kunalkushwaha.github.io/2026/12/19/cinematic-car-animation-without-a-video-model/

*Shot 2: the chase towards Fuji. The road, the lake and the mountain are placed from real map data. The cars, the grass and the light are code.*

Thirty-five seconds of rally cars on two real Japanese mountain roads. No video model drew any of these pixels.

I sent Claude Code (running Claude Fable 5.2) a link to Red Bull's ["Rally Driver Vs Drift Mountain Challenge"](https://youtu.be/Kyqhsds2gzw) and asked for graphics of that grade in three.js. First message at 20:55. At 23:54 the same evening, two finished 1080p shots.

> The AI didn't make the video. It wrote the program that makes the video.

About 6,000 lines of JavaScript and Python. A video model goes from prompt to pixels. This went from prompt to code to a deterministic renderer to pixels. The extra steps are the point: once the generator exists, the output is controllable, reproducible and editable, one change at a time.

In July I wrote about [vsim](https://kunalkushwaha.github.io/2026/07/08/deterministic-video-ai-writes-the-screenplay/), where the AI writes a screenplay and a deterministic renderer draws the frames. This is the same idea pushed much further, from explainer animations to a mountain road.

One calibration first: this is a good racing-game cinematic, not live action.


*Shot 1: the aerial hairpin, from a drone camera about 30 m from the car.*

| | Shot 1: aerial hairpin | Shot 2: chase towards Fuji |
|---|---|---|
| Place | Tsugaru Iwaki Skyline, Mount Iwaki | Road 730 below Mikuni Pass, above Lake Yamanaka |
| Length | 13.5 s | 21.5 s |
| Render, whole shot | **63 s** | **82 s** |
| Time to build | 2 hours | 51 minutes |

## Why code, when a prompt is faster?

A text-to-video model is the fast way to get a car on a mountain road. Code takes longer to set up, and gives you things a prompt can't:

- **The real place.** The road is the OpenStreetMap centreline on lidar elevation. Fuji sits on its real bearing from that road.
- **The same car in every frame.** It's one model file.
- **One change at a time.** When the trees were wrong, the fix was in the wind code. The road, the car's line and the camera stayed exactly as they were.
- **A re-render in about a minute,** at full resolution, after every change.

The cost is the flip side: only what someone builds is on screen. No clouds, no signposts, because nobody built them.

## How it works

| Stage | What happens | Tools |
|---|---|---|
| Analyse | Contact sheets of the reference, and a list of what makes its look | ffmpeg |
| World | Terrain at three scales and the road line, from real map data | Python |
| Assets | Car model, leaf and grass textures, all generated | Blender (headless), canvas |
| Motion | Car and camera for every instant of the shot | JavaScript |
| Render | Each frame is the average of 32 renders | three.js r187, WebGPU, headless browser |

**Real data for the big shapes.** The mountains and roads are never invented: OpenStreetMap roads, GSI Japan's 5 m lidar near the road, aerial photos for ground colour. They cost almost nothing and were never wrong. Every later problem was in something invented.

Real data also lets you pick a shot by arithmetic. The agent printed the road's compass heading every 40 m next to the bearing of Fuji's summit, 251°. The first stretch it built headed 300–350°, so Fuji would be in frame for about two seconds per hairpin. A stretch 300 m further up heads 269–278°, which puts the mountain just left of straight ahead. A line-of-sight test confirmed nothing blocks it, and the site was rebuilt around that stretch.

![The stretch used for shot 2, marked in metres along the road. The blue line points at Fuji's summit. Aerial photo: 国土地理院 / GSI Japan.](https://kunalkushwaha.github.io/2026/12/19/cinematic-car-animation-without-a-video-model/fuji_site_upper_road_map.jpg)

**Motion as a function of time.** The car isn't a physics simulation. It follows the road with a speed limit from curvature and a springy slip angle, and everything else (counter-steer, body roll, brake lights, smoke) falls out of those. The whole run is computed once and stored, so the car's state at any instant is a lookup. The camera is a pre-simulated spring rig steered by a keyframe table: metres behind, height, lens angle, pan.

**32 renders per frame.** This is most of the film look:

```js
for (let i = 0; i < spp; i++) {                         // spp = 32
  const t = t0 + ((i + 0.5) / spp) * (shutter / fps);   // spread across a 180° shutter
  advanceTo(t); pose(t);                                // car and camera looked up at t
  camera.setViewOffset(W, H, halton(i + 1, 2) - 0.5, halton(i + 1, 3) - 0.5, W, H);
  film.addSample();                                     // running mean
}
film.present();   // bloom, grade, lens distortion, grain
```

Real motion blur, and clean edges with no anti-aliasing pass. It's affordable because the scene runs in real time to begin with: 516 frames × 32 = 16,512 renders in 82 seconds, on one Mac with an Apple M5 Pro.

**Structure, not shading tricks.** The first forest was instanced blobs with clever leaf shading. An hour of shader work didn't make a ball look like a tree. When I asked for a better forest, the agent built plants the way plants are built: trunk, limbs and twigs carrying small cards of leaves drawn on a canvas. About 6 million leaf cards, and the render went from 51 s to 63 s.

![Before: ball trees on the left, a textured "brush" surface everywhere else.](https://kunalkushwaha.github.io/2026/12/19/cinematic-car-animation-without-a-video-model/p1_16_forest_before.jpg)

![After, same frame: branches show through the crowns, and the trees cast leaf-shaped shadows across the road.](https://kunalkushwaha.github.io/2026/12/19/cinematic-car-animation-without-a-video-model/p1_17_forest_after.jpg)

**The car is code too.** About 2,550 lines of Python in headless Blender: 22 cross-sections make the body, and the livery is painted as a function of 3D position so stripes line up across panels. The design and the sponsor names are invented. The rival car is the same script with a different row in a settings table.

![The car as plain grey with its real mesh edges.](https://kunalkushwaha.github.io/2026/12/19/cinematic-car-animation-without-a-video-model/car_clay_wire_rear34.png)

![The same script's cars in shot 2, drifting through a bend between slopes of pampas grass.](https://kunalkushwaha.github.io/2026/12/19/cinematic-car-animation-without-a-video-model/p2_final_drift_first_bend.jpg)

## The bug stills couldn't catch

The agent doesn't watch video. It reads stills and numbers, so it built its checks from those: its frame next to the reference frame, contact sheets of the whole shot, the same frame with one feature switched off. They caught a road 1.4 m too wide, a camera trailing the car by 7 m, and dark squares that turned out to be smoke sprites overwriting ambient occlusion's inputs.

Its first delivery of shot 1 said plainly that it had checked stills, not the video playing. So I played it. The trees were shaking.

Three causes. The wind used the shader's wall clock, and a render takes four to five times longer than the shot. Each leaf card swayed on its own while the branches stood still. And the sway was scaled by height up the plant, written as `positionLocal.y`, which for an instanced mesh in three.js is already moved to the tree's place in the world, 75–100 m up. Every leaf swayed as if it hung on a 100 m tree.

The first fix got two of the three. What found the third was a simple test: fix the camera, render two frames, subtract them.

![After the first, incomplete fix: two frames half a second apart, camera fixed. The tree crowns are in different places.](https://kunalkushwaha.github.io/2026/12/19/cinematic-car-animation-without-a-video-model/p1_19_wind_bug_two_frames_half_second_apart.jpg)

The real fix was one identifier:

```js
const y = positionGeometry.y.max(0);   // height in the plant's own space: 0 to 12 m
```

Stills don't verify motion. For anything that moves, run the fixed-camera test, then watch the video yourself.

## What I actually did

Six messages. A link and "this grade, in three.js". "Blender is on this computer, download what you need." "The car is good, can the forest be better?" "The trees are shaking. Do trees move that fast?" Then a question about a close-up near Fuji, and "go with your plan."

I didn't disappear from the work; I worked at a different level. I chose the reference. I judged what looked wrong, like the ball trees. I decided which flaws could ship (the list below). And I watched the playback the agent had told me it hadn't watched.

> Read what the agent says it did not check, and check that part yourself.

## What isn't there

- Grass within about 3 m of the lens reads as pale shrubs. Motion blur saves it.
- The wooded ridge below Fuji is a photo on terrain, dark and flat.
- No clouds, no roadside signs, no dust.
- The car follows a planned line. It can't react to anything.

## Try it

1. Pick one reference clip and one 10–20 s shot in it. Start with the camera furthest from everything, where simple assets hold up.
2. Have the agent list what makes the look before it writes code.
3. Get two commands working first: render a still at a given time, and render the whole shot to mp4. Everything after is a loop over those two.
4. Build real terrain, light and motion before the look. The first full-motion test ran 67 minutes in, with ball trees and a box for a car.

The software is free: three.js, a browser with WebGPU, Python, Blender, ffmpeg, OpenStreetMap, open elevation data and Poly Haven. The real costs were one evening of my time, the Claude Code usage, and the Mac it all ran on.

The pattern isn't about cars. Ask the model for the system that makes the output, not the output. It works for data visualisations, simulations and slides as well as video.

*Credits: road centrelines © OpenStreetMap contributors (ODbL). Elevation and aerial photos: 国土地理院 / GSI Japan; far-field elevation: Mapzen / AWS Terrain Tiles. Sky and ground textures: Poly Haven (CC0). The cars, liveries and sponsor names are original; no real make or brand is depicted. The reference film is linked for comparison only, and no footage from it is used.*
