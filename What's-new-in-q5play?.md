q5play is the official sequel to [p5play](https://p5play.org)! 🥳

Check out the alpha version [demos](https://q5js.substack.com/p/q5play-alpha0-demos-available) to see it in action. 🤩

But q5play isn't ready for public use yet, it's in an experimental, early phase of development. Stay tuned! 😯

## Design Goals

q5play is designed to be...

- more beginner friendly 👋🏻
- more powerful and ~10x faster! ⚡️
- a tool for teaching modern JavaScript 🧑‍🏫

p5play was primarily made for high school students (ages 14-18). My aim is to expand that audience both ways, to better serve teachers and students at the college and middle school levels, as well as hobbyists and indie game devs.

I'm "paving the cow paths": making improvements based on real world usage, feedback from educators, and analysis of student work. 🤝

I believe that kids deserve the best and having more sprites can equal more fun! So I'm excited to see you all explore the new possibilities that q5play unlocks. 🎉

## Paradigm Shifts

q5play will feel very familiar to p5play users, it represents a natural evolution of the API, not a radical overhaul. 🌳

p5play v3 was released just a few years ago, and it's actively enjoyed by hundreds of thousands of students, but its underlying software is over a decade old and becoming outdated. That's why q5play takes advantage of the latest web technologies, in anticipation of its use in the decade to come. 🔮

q5play be different from p5play in five important ways:

- New Graphics Renderer: Canvas2D → WebGPU ✍️
- New Physics Simulator: Box2D v2 → Box2D v3 🚀
- New Color Mode: Integer (0-255) sRGB → Float (0-1) HDR RGB 🌈
- New Sketch Format: Preload & Setup → File-Level 📄
- New Script Type: Classic Scripting → ES Modules 📦

Ah! Too many changes? 😬 Fear not, I can explain!

As the name change implies, q5play is built to work with [q5.js](https://q5js.org) for graphics, a modern alternative to p5.js that's optimized for interactive art. q5's WebGPU renderer is so efficient, it can draw up to 32x more shapes per frame than p5.

Box2D v3 is a massive upgrade over v2, representing 17 years of advancements in physics simulation. It offers better performance, stability, and features. box2d3-wasm is a direct port from C to WebAssembly that can handle ~10x more physics bodies. That means thousands of sprites onscreen at 60fps compared to a few hundred.

Writing sketches in ES modules requires a shift away from the traditional p5.js structure. Although this structure provided a clear separation of concerns, it also caused confusion. Students would often forget they couldn't use p5 functions on the file level, but tediously needed to declare variables there.

q5 eliminates the need for `preload()` and `setup()` functions, enabling users to declare and define variables on the file level. Simply run `await createCanvas()` at the top of a sketch to start using q5play. By default, q5 will still preload assets in parallel, ensuring they're loaded before the draw loop starts. Preload is dead, long live preloading!

Quick, what's 1/4th of 256 and subtract 1? sRGB color math might seem easy for those of us who've memorized the powers of two, but not for young students that don't even know about exponents yet. q5 WebGPU uses float color math (0-1) by default, which is easier to deal with. HDR colors also enable brighter and more vibrant visuals. Via some behind the scenes magic, `color` still accepts hex color strings (like "#fff"). Also, `colorMode(RGB, 255)` can be used to switch back to integer color values if desired.

## Progress Reports

- [October 2025](https://q5js.substack.com/p/q5play-progress-report)
- [January 2025](https://q5js.substack.com/p/my-plans-for-q5play)

## New Features

`sprite.colliders` and `sprite.sensors` are arrays that store the colliders and overlap sensors associated with a sprite. You can edit their properties individually, in addition to getter/setters like `sprite.friction`, which edit all colliders at once.

`sprite.surfaceSpeed` is the speed at which the surface of a sprite moves, affecting any other sprites that are in contact with it (like a conveyor belt).

`sprite.rollingResistance` simulates friction that slows down a rolling object over time, like a soccer ball rolling to a stop on high grass.

## Changes

`new Canvas()` removed, use `await createCanvas()` instead. "await" rhymes with "create", making it easy to remember!

`update()` is a user defined function (like `draw()`) that q5play runs before updating the physics simulation. This is useful for handling user input, since doing so in `draw()` would lead to one frame of input lag.

`draw()` is now run after the physics simulation update.

`sprite.physics` can't be set to "none", in favor of more granular control. If you want to temporarily disable physics for a sprite, set `sprite.physicsEnabled = false`. To temporarily disable collision run `sprite.passes(allSprites)`. If you want to delete a sprite's default collider run `sprite.deleteColliders()`.

`Visual` is a new class that `Sprite` extends. Create a `Visual` object if you don't need any of the physics inherent to a sprite and just want to display an animation or image that q5play will auto-draw, affected by camera movement.

`ani.draw` was removed. Use `animation` for standalone playback instead or add the animation to a `Sprite` or `Visual` instance.

`ani.rotation` removed. `ani.offset` and `ani.scale` will only be applied if the ani is displayed by a `Sprite` or `Visual`. The `animation` function for displaying `Ani` objects, does not apply any transformations, making it more like the `image` function.

`addAni(spriteSheetUrl: string, frames: number, atlas?: object)` is the new overload signature for loading simple sprite sheet animations. If the size of the sprite is defined elsewhere and matches the size of the frames (common use case), then the `atlas` parameter becomes optional.

`addAni(imageUrl: string, frames: string)` is the new overload signature for loading image sequence animations. Note that the `frames` parameter must now be a string instead of a number.

`sprite.pos`/`sprite.postion`, `sprite.vel`/`sprite.velocity`, and other 2D-vector props can now be set using an array with two elements `[x, y]` (preferred), in addition to an object with `x` and `y` properties (slower).

`sprite.resetCenterOfMass()` removed in favor of setting `sprite.centerOfMass = [0, 0]`.

`sprite.fixedCenterOfMass` property added, which is true by default. It prevents the center of mass from being recalculated (moved) when adding or removing colliders or sensors. Set it to false to allow dynamic center of mass recalculation.

`sprite.offset` was removed since it was rarely used and caused confusion with `sprite.ani.offset` and `sprite.img.offset`, which visually offsets imagery relative to the sprite's position. To achieve a similar effect, you can remove a sprite's default collider and use `sprite.addCollider()` with offset parameters. In a future release, changing collider and sensor positions relative to their physics body might be possible.

`sprite.move`, `sprite.moveTo`, `sprite.moveTowards`, `sprite.rotate`, `sprite.rotateTo`, `sprite.rotateTowards` functions have been removed. They will be implemented differently to be more robust in regards to physics or replaced by alternative methods.

`sprite.tileSize` removed in favor of explicit controls for everything that went into that effect: `world.meterSize`, `q5play.snapToGrid`, and `q5play.gridSize`

## Planned Features

`sprite.passes(other)` will be a new contact relationship that's similar to `sprite.overlaps(other)`, but it won't create or use sensors to check overlaps, instead it'll simply enables sprites to pass through each other without any collision response.

`sprite.draggable` property will allow users to click and drag sprites with the mouse. It'll use a `GrabberJoint` behind the scenes for robust physics interaction.

## Ideas

`sprite.overlaps(other)` could only creates default sensors on the sprite (if it has none), but not the other sprite or group of sprites. This could be better for performance when checking overlaps against large groups of sprites that don't otherwise need sensors.

`q5play.background` could be set to a color, enabling the creation of simple sketches without user defined `update()` and `draw()` functions. q5play would automatically draw the background and sprites. You could say, "Look ma, no function declarations!". Great for beginners and shortening examples.

`sprite.colliders` and `sprite.sensors` could draw separate imagery.

`q5play.anis` could be a new global object that stores all loaded animations. Use `q5play.anis[name]` to retrieve an animation by name.
