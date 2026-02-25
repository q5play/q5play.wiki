## q5 Web Editor

I highly recommend using the [q5 Web Editor](https://codevre.com/q5-editor?template=q5play), which lets you create and share your q5play projects online!

- easy to use minimalist interface
- inline documentation for q5 WebGPU and q5play
- advanced auto-complete
- virtual file system with folders
- top-notch JavaScript module support
- no installation required

Launch the q5 Web Editor:

👉 <https://codevre.com/q5-editor?template=q5play> 🚀

## HTML

To use q5play in your own HTML, be sure to set the script type to "module".

```html
<script type="module" src="https://q5js.org/q5.js"></script>
<script type="importmap">
{ "imports": {
	"box2d3-wasm": "https://q5play.org/Box2D.deluxe.mjs"
} }
</script>
<script type="module" src="https://q5play.org/q5play.js"></script>

<script type="module" src="sketch.js"></script>
```