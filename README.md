# I build games for the browser

My current project is **[Overdrive](https://github.com/Omraj-1405/Overdrive)**, a 3D arcade racer. I'm exploring how steering, camera movement and sound work together to make a car feel fast.

[![Play Overdrive · an orange sports car on the coast at sunset](https://raw.githubusercontent.com/Omraj-1405/Overdrive/main/media/overdrive.jpg)](https://omraj-1405.github.io/Overdrive/)

**[Play in your browser](https://omraj-1405.github.io/Overdrive/)** &nbsp; · &nbsp; [Watch the 14-second demo](https://omraj-1405.github.io/Overdrive/media/lap.mp4) &nbsp; · &nbsp; [Explore the source](https://github.com/Omraj-1405/Overdrive/tree/main/src)

## What I'm working on

- **Driving physics** &nbsp; A fixed 120 Hz simulation keeps steering and crash recovery independent of the drawing rate.
- **Racing AI** &nbsp; Opponents check the gap ahead and look for faster traffic behind before changing lanes.
- **Graphics and audio** &nbsp; WebGL 2 draws the tracks and cars. The Web Audio API changes engine pitch with the throttle.

One test I like is simple. Can you win just by holding the accelerator? The [driving tests](https://github.com/Omraj-1405/Overdrive/blob/main/tests/traffic.cjs) try it on three circuits at every difficulty.

[How Overdrive works](https://github.com/Omraj-1405/Overdrive/blob/main/ARCHITECTURE.md) &nbsp; · &nbsp; [Project credits and AI assistance](https://github.com/Omraj-1405/Overdrive/blob/main/CREDITS.md)
