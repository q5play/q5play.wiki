q5play is the official sequel to [p5play](https://p5play.org)! 🥳

Check out these [demos](https://codevre.com/profile?uid=bTC7gjpSpkTgfyD7VRiZdh3iJFw2) to see it in action. 🤩

q5play is currently in the public beta phase of development. 😯

## Design Goals

q5play is designed to be...

- more beginner friendly 👋
- more powerful and ~10x faster! ⚡️
- a tool for teaching modern JavaScript 🧑‍🏫

p5play was primarily made for high school students (ages 14-18). My aim is to expand that audience both ways, to better serve teachers and students at the college and middle school levels, as well as hobbyists and indie game devs.

I'm "paving the cow paths": making improvements based on real world usage, feedback from educators, and analysis of student work. 🤝

More sprites can equal more fun! So I'm excited to see you all explore the new possibilities that q5play unlocks. 🎉

## Paradigm Shifts

q5play will feel very familiar to p5play users, it represents a natural evolution of the API, not a radical overhaul. 🌳

p5play v3 was released just a few years ago, and it's actively enjoyed by ~50,000 users, but its dependencies are over a decade old and becoming outdated. That's why q5play takes advantage of the latest web technologies, in anticipation of its use in the decade to come. 🔮

q5play is different from p5play in five important ways:

- New Graphics Renderer: Canvas2D → WebGPU ✍️
- New Physics Simulator: Box2D v2 → Box2D v3 🚀
- New Color Mode: Integer (0-255) sRGB → Float (0-1) HDR RGB 🌈
- New Sketch Format: Preload & Setup → File-Level 📄
- New Script Type: Classic Scripting → ES Modules 📦

Ah! Too many changes? 😬 Fear not, I can explain!

As the name change implies, q5play is built to work with [q5.js](https://q5js.org) for graphics, a modern alternative to p5.js that's optimized for interactive art. q5's WebGPU renderer is so efficient, it can draw up to 100x more shapes and text per frame than p5.

Box2D v3 is a massive upgrade over v2, representing 17 years of advancements in physics simulation. It offers better performance, stability, and features. box2d3-wasm is a direct port from C to WebAssembly that can handle ~10x more physics bodies. On good hardware, that means thousands of sprites onscreen at 60fps compared to a few hundred.

Writing sketches in ES modules requires a shift away from the traditional p5.js structure. Although this structure provided a clear separation of concerns, it also caused confusion. Students would often forget they couldn't use p5 functions on the file level, but tediously needed to declare variables there.

q5 eliminates the need for `preload()` and `setup()` functions, enabling users to declare and define variables on the file level. Simply run `await Canvas()` at the top of a sketch to start using q5play. By default, q5 will still preload assets in parallel, ensuring they're loaded before the draw loop starts. Preload is dead, long live preloading!

Quick, what's 1/4th of 256 and subtract 1? sRGB color math might seem easy for those of us who've memorized the powers of two, but not for young students that don't even know about exponents yet. q5 WebGPU uses float color math (0-1) by default, which is easier to deal with. HDR colors also enable brighter and more vibrant visuals. Via some behind the scenes magic, `color` still accepts hex color strings (like "#fff"). Also, `colorMode(RGB, 255)` can be used to switch back to integer color values if desired.

## Progress Reports

- [March 2026](https://open.substack.com/pub/q5js/p/whats-new-in-q5play)
- [February 2026](https://q5js.substack.com/p/q5play-public-beta)
- [November 2025](https://q5js.substack.com/p/q5play-progress-report-november-2025)
- [October 2025](https://q5js.substack.com/p/q5play-progress-report)
- [January 2025](https://q5js.substack.com/p/my-plans-for-q5play)

## New Features

New physics collider and overlap sensor shapes: rounded rectangles, capsules, rounded polygons, and capsule chains.

`world.explodeAt()` applies an explosion at a given point.

Simple file-level sketches can run without user defined `update()` and `draw()` functions, only if they don't load anything. You can say, "Look ma, no function declarations!". It's great for making simple, small examples.

`sprite.colliders` and `sprite.sensors` are arrays that store the colliders and overlap sensors associated with a sprite. You can edit their properties individually, like `sprite.collider[0].friction = 2`, in addition to setting them on the sprite, like `sprite.friction = 5`, which edits all the sprite's colliders at once.

`Sprite.withSensor()` is a new static method for creating a sprite with an overlap sensor, instead of a collider. This way you don't have to create a sprite, delete its default collider, and then add a sensor.

`sprite.surfaceSpeed` is the speed at which the surface of a sprite moves, affecting any other sprites that are in contact with it (like a conveyor belt).

`sprite.rollingResistance` simulates friction that slows down a rolling object over time, like a soccer ball rolling to a stop on high grass.

`sprite.pos`/`sprite.position`, `sprite.vel`/`sprite.velocity`, and other 2D-vector props can now be set using an array with two elements `[x, y]` (preferred), in addition to an object with `x` and `y` properties.

`group.visualOnly` can be set to true to prevent new group sprites from having a physics body: no collider or sensors. Sprites without physics must have an image or animation to be displayed. Only sprites created after setting this flag will be affected, it's not a trait propagated to existing sprites.

`sprite.centerOfMass` changes the center of mass, which is also the point the sprite rotates around.

`sprite.fixedCenterOfMass` setting added, which is true by default. It prevents the center of mass from being recalculated (moved) when adding or removing colliders or sensors. Set it to false to allow dynamic center of mass recalculation.

`sprite.offset` removed for better performance and to avoid confusion with the `offset` property of animations/images. Instead you can change `sprite.centerOfMass` or remove the default collider and use `sprite.addCollider()` with the desired offset.

`addAni(spriteSheetUrl: string, frames: number, frameSize?: string)` provides a simpler way to add a sprite sheet animation to a Sprite or Group. If the image solely consists of one row of frames, as is common, the size of the frames will be calculated based on the frame count. For single animation sprite sheets with multiple rows, frame size can be specified as a string like this: "16x16".

`addAnis(spriteSheetUrl?: string, frameSize?: string, atlases: object)` provides a way to add multiple animations from a single sprite sheet.

`group.anis` enables animations added to a group to inherit animation state and display properties. It's been revamped to work with group hierarchies.

`Visual` objects are a high performance way to display images and animations with respect to the camera but without costly transforms, like scaling and rotation, which is the bottleneck for Sprite drawing performance. It can be used for particle systems, backgrounds, tile maps, and parallax layers that don't require physics interaction. They have `x`, `y`, `vx` (velocity x), and `vy` (velocity y) properties. They also have a `life` property that can be used to determine when to stop showing the visual.

`Visuals` class is an array of `Visual` instances. Visuals are not drawn automatically by q5play, so you must use `visuals.draw()` to draw them. They also have a `cull` method that can be used to avoid drawing visuals that are outside of the camera view. Visuals do not get deleted from the array when they are culled or when their life runs out, they are simply not drawn. This allows for efficient reuse of `Visual` instances and avoids array splicing operations.

`mouse.scrollDelta` is a vector that provides the amount scrolled since the last frame, useful for zooming and scrolling interactions without having to define the `mouseWheel` function.

`GrabberJoint` constructor accepts a pointer object (like `pointer` or `mouse`) as an optional first input parameter. This will automatically set the joint's offsetB based on the distance between the pointer and the grabbed sprite at the moment of grabbing, enabling more natural dragging interactions without needing to manually set the offset.

## Changes

Use `await Canvas()` to start a sketch instead of `createCanvas()`. "await" rhymes with "create", making it easy to remember!

`update()` is a user defined function (like `draw()`) that q5play runs before updating the physics simulation. This is useful for handling user input, since doing so in `draw()` would lead to one frame of input lag.

`draw()` is now run after the physics simulation update.

`sprite.passes(other)` is a new contact relationship that's similar to `sprite.overlaps(other)`, but it doesn't create or use sensors to check overlaps, instead it'll simply enables sprites to pass through each other without generating collision or overlap events, for better performance.

`sprite.collider` replaced by `sprite.physics`/`sprite.physicsType`, which is a more accurate name because this setting affects sprite's entire physics body, not just its collider. Valid values are: "dynamic", "static", and "kinematic". The default is "dynamic".

`sprite.physics` can't be set to "none", in favor of more granular control. To temporarily disable physics for a sprite, set `sprite.physicsEnabled = false`. To temporarily disable collisions with all sprites run `sprite.passes(allSprites)`. If you want to delete a sprite's collider(s) run `sprite.deleteColliders()`. If you want to create a sprite that will never have a physics body, set `group.visualOnly = true` before creating the sprite.

`sprite.pos`/`sprite.position` and joint offsets are not q5.Vector instances, only `sprite.vel`/`sprite.velocity` is.

`loadAni` removed. Add an animation to a `Sprite` or `Group` instance instead. Standalone animations were rarely used in p5play, so this was done to simplify the API.

`ani.draw` removed. Use the `animation` function for standalone playback instead.

`ani.rotation` removed. Either set `sprite.rotation` to rotate a sprite with an animation or define `sprite.draw` to customize how an animation is drawn.

`ani.offset` and `ani.scale` will only be applied if the ani is displayed by a `Sprite`. The `animation` function for displaying `Ani` objects, does not apply any transformations, making it more like the `image` function.

`addAni` and `addAnis` return a Promise that enable users to wait for animations to load.

`Tiles` replaced by `group.addTiles(...)`, which creates and adds sprites to a group based on a string or 2D array of strings with tile indices. This enables more than one layer of tiles to be added to a group and more efficient reuse of existing groups.

`sprite.resetCenterOfMass()` removed in favor of setting `sprite.centerOfMass = [0, 0]`.

`addAni(imageUrl: string, frames: string)` is the new way to load image sequence animations. Note that the `frames` parameter is a string, instead of a number. For example `player.addAni('walk001.png', '005')` would load five images: "walk001.png" through "walk005.png".

`addAnis(spriteSheetUrl?: string, frameSize?: string, atlases: object)` is a new convenience method for adding multiple animations from a single sprite sheet. The `frameSize` parameter can define the size of each frame in the sprite sheet. The `anis` parameter is an object that defines multiple animations, where each key is the animation name and each value is an object with properties like `row` and `frames`.

`GlueJoint` joints now have editable `offsetA` and `offsetB` vectors to set the local offsets of each sprite from the joint position.

`sprite.tileSize` removed in favor of explicit controls for everything that went into that effect: `world.meterSize`, `q5play.snapToGrid`, and `q5play.gridSize`.

`sprite.remove()` replaced with explicit `sprite.delete()`, to avoid confusion between removing a sprite from a group vs deleting a sprite or a group entirely. Similarly named functions were also changed. `group.remove(sprite)` is a convenience wrapper for `group.splice(sprite, 1)` and `group.delete()` deletes the entire group and all its sprites.

Chains can't be created using an array of arrays of [distance, angle] anymore, this Sprite constructor input arg format is now used for arrays of relative vertices. On a lengths and angles array set `absoluteAngles` to true and the angles will be treated as absolute instead of relative to the previous vertex.

`sprite.mouse` removed, use `world.getSpritesAt(mouse)` instead or `mouse.hoveringOn(sprite)` to check if the mouse is hovering over a sprite.

`sprite.grabbable = true` provides an easy way for users to click and drag sprites with pointers. It uses a `GrabberJoint` behind the scenes for robust physics interaction.

`sprite.move`, `sprite.moveTo`, `sprite.rotate`, and `sprite.rotateTo` functions have been removed in favor of encouraging the use of alternative methods that respect physics.

## Box2D v3 Changes

You can make physically robust, very long chains of sprites connected by joints, to emulate wood plank rope bridges and swinging vines. This was impossible in v2.

`GlueJoint` (which uses Box2D's `WeldJoint`) is more brittle than it was in v2. Apply too much force and the joint will be removed, this is done too avoid the crazy behavior of these joints when they react to too much stress. To create unbreakable bonds between shapes, it's best to use `sprite.addCollider()` to create a single physics body with multiple shapes instead of multiple sprites connected by glue joints.

## TODO

The following features are currently in development:

- `world.rayCast`
- `sprite.applyWindForce`
- `WheelJoint`
- `HingeJoint`
- `SliderJoint`

## Planned

`sprite.overlaps(other)` could only create default sensors on the sprite (if it has none), but not the other sprite or group of sprites. This would be better for performance when checking overlaps against large groups of sprites that don't otherwise need sensors.

## Performance Testing

For best results, use a Chromium based browser such as Google Chrome or Edge.

Safari and Firefox perform significantly worse.

With a MacBook Air 2020 (Apple M1), q5play can handle up to 5,000 physics-enabled sprites, 20,000 visual-only sprites, or 100,000 visual particles at 60fps.

With a MacBook Air 2025 (Apple M4), q5play can handle up to 8,000 physics-enabled sprites, 30,000 visual-only sprites, or 200,000 visual particles at 60fps.
