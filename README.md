# trench-run-webgl-demo
Star Wars style trench run using WebGL

# View the published version

https://ansolis.github.io/trench-run-webgl-demo/trench_run.html

# Claude prompt and response (web)

> Could you create an .html file with embedded JavaScript code that would render full-screen simulator a flying through the Death Star trench, like in Star Wars, with all textures and geometry generated procedurally on the fly, where the point of view mostly flies inside the trench, but sometimes briefly rises above the trench to show the surface of the Death Star? You can drop some of these requirements if you think they add too much complexity for a job for the Free Claude plan.

I've written `trench_run.html`. It is one self-contained file with no libraries or assets, so it works offline. I haven't run it in a browser, so I can't say how it looks or performs on your machine.

What it does

- Trench flight: You fly low along a winding trench with sculpted walls, floor machinery and pipes. Every few seconds the camera tilts and shifts as it follows the curves. The walls and floor have panel lines, windows and light strips, and there are shadows and fog.
- Rising above: Every 46 seconds you rise out of the trench for about 10 seconds. The camera looks down at a surface of tower blocks that curves away to the horizon.
- Procedural: All of it is generated on the fly, with no images. The sky has stars and a banded gas-giant planet.

Controls

- Click for fullscreen.
- Mouse to look around.
- `+ / -` to change speed.
- `Q` to cycle render quality.
- `Space` to pause.

Performance: The scene is raymarched in a fragment shader, so it is GPU-heavy. It starts at 70% resolution and lowers itself automatically if the frame rate drops below about 24 fps. If it is still choppy, press Q to cycle quality.

Left out: I dropped overhanging structures such as bridges across the trench, because the heightfield-style scene can't represent them cheaply. I also left out lasers and enemy ships. Say if you want either added; lasers would be the easier of the two.