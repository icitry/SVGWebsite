# SVGWebsite

[Link to the video](https://youtu.be/6ntjyP8hhGs)

You probably heard about SVGs - those things you use for website logos. Well, what if instead of just a simple image, it was the entire website instead?

Well I made an entire Web App, including HTML, CSS, JS functionality, with embedded storage and also sharing and merging data between users - all inside what many think is just another image format.

---

## Live Demos

GitHub `raw` domains enforce a strict `Content-Security-Policy` and sandboxing, which blocks script execution in SVGs:

```text
Blocked script execution in '...' because the document's frame is sandboxed and the 'allow-scripts' permission is not set.
```

Use these **GitHack** links to bypass the sandbox and run the embedded logic:

* 🎨 [Color Palette Generator](https://raw.githack.com/icitry/SVGWebsite/main/iter2/output/color_palette_gen.svg)
* 🔢 [Counter App](https://raw.githack.com/icitry/SVGWebsite/main/iter2/output/counter_app.svg)
* ✅ [Todo App](https://raw.githack.com/icitry/SVGWebsite/main/iter2/output/todo_app.svg)

---

## Build System

The [iter2/bundler/svg_bundler.js](https://github.com/icitry/SVGWebsite/blob/main/iter2/bundler/svg_bundler.js) utility automates the SVG encapsulation process using `esbuild`:

1. **JS Bundling**: Minifies and bundles `app.js` and `runtime.js`.
2. **XHTML Inlining**: Injects HTML/CSS into a `<foreignObject>` (XHTML namespace).
3. **State Initialization**: Seeds an `application/json` script tag for client-side persistence.
4. **SVG Wrapping**: Compiles all assets into a standalone `.svg` container.

