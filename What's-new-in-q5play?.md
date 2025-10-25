q5play is currently in the early stages of development and not ready for public use! Although [alpha demos are available](https://q5js.substack.com/p/q5play-alpha0-demos-available).

q5play is the official sequel to [p5play](https://p5play.org).

## Progress Reports

- [October 2025](https://q5js.substack.com/p/q5play-progress-report)
- [January 2025](https://q5js.substack.com/p/my-plans-for-q5play)

## API Changes

- removed `new Canvas`, use `createCanvas` instead
- removed physics type of `NONE`, either use a standalone animation or `sprite.removeColliders()` explicitly
- `sprite.tileSize` removed in favor of explicit controls for everything that went into that effect: `world.meterSize`, `p5play.snapToGrid`, and `p5play.gridSize`
- `animation` and `ani.draw`, functions for displaying `Ani` objects, do not apply any transformations, making them more like the `image` function
- `ani.rotation` removed, add the animation to a sprite and use `sprite.rotation` or use `translate` and `rotate` to transform the rotation of standalone animations
- `ani.offset` and `ani.scale` will only be applied if the ani is displayed by a sprite
- `sprite.move`, `sprite.moveTo`, and `sprite.moveTowards` functions have been removed, they will be implemented differently in q5play
- `pass`/`passes` will be added as a relationship between sprites, in addition to `overlap` and `collide`, but unlike `overlap` it will not create sensors on the sprites, just letting them pass through each other without checking overlaps
