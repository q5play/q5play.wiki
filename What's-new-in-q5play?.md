q5play is the official sequel to [p5play](https://p5play.org)! 😄

It's in the early stages of development and not ready for public use, although [alpha demos are available](https://q5js.substack.com/p/q5play-alpha0-demos-available).

## Paradigm Shifts

q5play is designed to be...

- more beginner friendly 👋🏻
- more powerful for game devs 🎮
- ~10x faster! ⚡️
- a tool for teaching modern JavaScript 🧑‍🏫

Therefore, it'll be different from p5play in five important ways:

- New Graphics Renderer: Canvas2D → WebGPU ✍️
- New Physics Simulator: Box2D v2 → Box2D v3 🚀
- New Color Mode: Integer (0-255) RGB → Float (0-1) HDR RGB 🌈
- New Sketch Format: Preload & Setup → File-Level 📄
- New Script Type: Classic Scripting → ES Modules 📦

Ah! Too many changes? Fear not, I can explain!

p5play has been enjoyed by hundreds of thousands of students over the past decade. However, its underlying software is now a decade old and is becoming outdated. That's why q5play is being developed at the current cutting edge, in antcipation of the decade to come.

As the name change implies, q5play is built to work with [q5.js](https://q5js.org) for graphics, a modern alternative to p5.js that's optimized for interactive art.

Box2D v3 for physics is a massive upgrade. box2d3-wasm is a direct port from C to WebAssembly, which is ~10x faster than planck.js.

Writing sketches in ES modules requires a shift away from the traditional p5.js structure. q5 eliminates the need for `preload()` and `setup()` functions, enabling users to declare and define everything on the file level.

Simply run `await createCanvas()` at the top of your sketch to start using q5play. By default, when you run functions like `loadImage()` and `sprite.addAni()` on the file level, q5 will preload the assets in parallel, ensuring they are loaded before the draw loop starts. Preload is dead, long live preloading!

## Progress Reports

- [October 2025](https://q5js.substack.com/p/q5play-progress-report)
- [January 2025](https://q5js.substack.com/p/my-plans-for-q5play)

## New Features

`sprite.colliders` and `sprite.sensors` are arrays that store the colliders and overlap sensors associated with a sprite. You can edit their properties individually, in addition to existing getter/setters like `sprite.friction` which edit all colliders at once.

`sprite.surfaceSpeed` property is the speed at which the surface of a sprite moves, affecting any other sprites that are in contact with it (like a conveyor belt).

`sprite.rollingResistance` property simulates friction that slows down a rolling object over time, like a soccer ball rolling to a stop on high grass.

## Migration from p5play

`new Canvas()` removed, use `await createCanvas()` instead.

`update()` is a user defined function (like `draw()`) that q5play runs before updating the physics simulation. This is useful for handling user input, since doing so in `draw()` would lead to one frame of input lag. `draw()` is now run after the physics update.

`sprite.physics` can't be set to "none", in favor of more granular control. If you want to temporarily disable physics for a sprite, set `sprite.physicsEnabled = false`. To temporarily disable collision run `sprite.passes(allSprites)`. If you want to delete a sprite's default collider run `sprite.deleteColliders()`.

`Visual` is a new class that `Sprite` extends. Create a `Visual` object if you don't need any of the physics inherent to a sprite and just want to display an animation or image that q5play will auto-draw, affected by camera movement.

`ani.draw` was removed. Use `animation` for standalone playback instead or add the animation to a `Sprite` or `Visual` instance.

`ani.rotation` removed. `ani.offset` and `ani.scale` will only be applied if the ani is displayed by a `Sprite` or `Visual`. The `animation` function for displaying `Ani` objects, does not apply any transformations, making it more like the `image` function.

`addAni(spriteSheetUrl: string, frames: number, atlas?: object)` is the new overload signature for loading simple sprite sheet animations. If the size of the sprite is defined elsewhere and matches the size of the frames (common use case), then the `atlas` parameter becomes optional.

`addAni(imageUrl: string, frames: string)` is the new overload signature for loading image sequence animations. Note that the `frames` parameter must now be a string instead of a number.

`sprite.pos`/`sprite.postion`, `sprite.vel`/`sprite.velocity`, and other 2D-vector props can now be set using an array with two elements `[x, y]` (preferred), in addition to an object with `x` and `y` properties (slower).

`sprite.resetCenterOfMass()` removed in favor of setting `sprite.centerOfMass = [0, 0]`.

`sprite.fixedCenterOfMass` property added, which is true by default. It prevents the center of mass from being recalculated (moved) when adding or removing colliders or sensors. Set it to false to allow dynamic center of mass recalculation.

`sprite.offset` was removed since it was rarely used and caused confusion with `sprite.ani.offset` and `sprite.img.offset`, which visually offsets imagery relative to the sprite's position. To achieve a similar effect, you can remove a sprite's default collider and use `sprite.addCollider()` with offset parameters. If you just want to change the sprite's center of mass, set `sprite.centerOfMass`.

`sprite.move`, `sprite.moveTo`, `sprite.moveTowards`, `sprite.rotate`, `sprite.rotateTo`, `sprite.rotateTowards` functions have been removed. They will be reimagined to be more robust in regards to physics.

`sprite.tileSize` removed in favor of explicit controls for everything that went into that effect: `world.meterSize`, `q5play.snapToGrid`, and `q5play.gridSize`

## Planned Features

`sprite.passes(other)` will be a new contact relationship that's similar to `sprite.overlaps(other)`, but it doesn't create or use sensors to check overlaps, instead it simply enables sprites to pass through each other without any collision response.

`sprite.draggable` property will allow users to click and drag sprites with the mouse. It'll use a `GrabberJoint` behind the scenes for robust physics interaction.

## Ideas

`sprite.overlaps(other)` could only creates default sensors on the sprite (if it has none), but not the other sprite or group of sprites. This could be better for performance when checking overlaps against large groups of sprites that don't otherwise need sensors.

`q5play.background` could be set to a color, enabling the creation of simple sketches without user defined `update()` and `draw()` functions. q5play would automatically do the background and draw sprites. You could say, "Look ma, no function declarations!". Great for beginners, prototyping, and shorter examples.

`sprite.colliders` and `sprite.sensors` could draw separate imagery.

`q5play.anis` could be a new global object that stores all loaded animations. Use `q5play.anis[name]` to retrieve an animation by name.
