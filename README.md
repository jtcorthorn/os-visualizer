# OS Visualizer

Map a folder of Markdown files and find broken links before moving your work.

[Open the live tool](https://jtcorthorn.github.io/os-visualizer/) · [Download v1.0.0](https://github.com/jtcorthorn/os-visualizer/archive/refs/tags/v1.0.0.zip)

## First run

Extract the ZIP and open index.html in a current desktop browser. Everything runs locally, including the example. No build, account or network required.

The sample shows four files and one missing target. Select Photos.md to find its incoming link.

## Try your own data

Use a JSON object with file paths as keys and arrays of root-relative destinations as values. Or choose a small folder in Chrome. Pin a baseline, edit or import again, and compare file names and links.

Copy this starter into the editor or load example.json.

```json
{
  "Home.md": [
    "Research/Field.md",
    "Design.md",
    "Launch.md"
  ],
  "Research/Field.md": [
    "Design.md",
    "Photos.md"
  ],
  "Design.md": [
    "Launch.md"
  ],
  "Launch.md": [
    "Home.md"
  ]
}
```

Folder import reads up to 150 Markdown files and 5 MB. It recognizes simple relative Markdown links ending in .md, ignoring anchors and web URLs. Code blocks may yield false matches. Paths are case-sensitive. Renames appear as removal and addition. The folder stays unchanged.

## Check a change

Replace Photos.md with Design.md. The missing count should drop to zero. Restore the example with Reset. Export the result as JSON before closing the tab. Edits live only in the page. Keep sensitive inputs and exports private.

## Credits

Original browser implementation, graphics and fictional example by the OS Visualizer contributors. MIT licensed. See [LICENSE](LICENSE).
