# Client Craft Visual Builder for Umbraco

[![NuGet](https://img.shields.io/nuget/v/ClientCraft.VisualBuilder.Umbraco?label=NuGet&color=3544B1)](https://www.nuget.org/packages/ClientCraft.VisualBuilder.Umbraco)
[![Downloads](https://img.shields.io/nuget/dt/ClientCraft.VisualBuilder.Umbraco?label=downloads&color=3544B1)](https://www.nuget.org/packages/ClientCraft.VisualBuilder.Umbraco)
[![Umbraco 17 and 18](https://img.shields.io/badge/Umbraco-17%20%7C%2018-3544B1)](https://marketplace.umbraco.com/package/clientcraft.visualbuilder.umbraco)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)](https://dotnet.microsoft.com/)
[![MIT license](https://img.shields.io/badge/license-MIT-2E7D32)](https://github.com/ClientCraft/visual-builder/blob/main/LICENSE)

**Edit your Umbraco pages the way they look.** Your real page, rendered by your own templates, becomes the editor. Click
a headline and type. Drag a section somewhere else. Restyle it for phones. Then press Umbraco's own **Save and publish**.

No new document types. No content migration. No lock-in. Your blocks, your templates, your data.

![Editing a live Umbraco page in the Visual Builder](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/hero-edit.gif)

```bash
dotnet add package ClientCraft.VisualBuilder.Umbraco
```

Two more lines and you're editing: see [Install](#install). Free and MIT licensed.

## Why editors and developers like it

- **Editors see what visitors see.** No more guessing which form field is which section of the page.
- **Developers keep control.** It works with the Block Grid and Block List types and views you already have. Nothing in
  your schema changes, and editors can only insert blocks your grid allows.
- **Umbraco stays Umbraco.** Saving, publishing, permissions, scheduling and version history are Umbraco's own. One
  click switches back to the standard Content view.
- **Design stays on brand.** A site-wide design library gives editors your colours, type and spacing instead of hex codes.

---

## Build in real time

The canvas is not a preview or a mock-up: it's your site, with its own CSS, fonts and scripts, rendered live inside the
backoffice. Open **Insert**, search your own block types (or saved patterns) and drag one onto the page. Fill in its
fields and the new section takes shape as you type. Only blocks your grid allows in that spot are offered, so editors
can't break your layout, and nothing is saved until you press Save.

![Building a page in real time](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/insert-block.gif)

## Type straight onto the page

Double-click any headline, label, paragraph or button text and just type. Press Enter (or click away) and the text is
written back to the right Umbraco property; Esc cancels and one undo puts it back. No forms, no hunting for the right
field.

![Typing directly on the page](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/inline-edit.gif)

## Change properties on the fly

Select a block and open its properties in a drawer, organised by your own Umbraco tabs. Change text, rich text, images,
links or toggles and watch the page update while you work. Fields the page doesn't show (a link URL, an alt text) are
one click away in the block toolbar's **Settings** menu.

![Changing block properties in the drawer](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/properties.gif)

## Every field mapped to its element, automatically

The Visual Builder reads your block data and matches each property to the element that shows it on the page, with no
markup changes needed. Select a block and hover: each field is outlined with its name. Double-click one to type, or to
jump straight to it in the drawer when it's rich text or media.

![Fields mapped to the page elements](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/auto-map.gif)

## Move anything, easily

Grab a block by its handle and drag it where it belongs, across sections and grid areas. Or use the toolbar to move up,
move down, duplicate, hide or delete. Every step can be undone.

![Dragging a block to a new place](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/move-block.gif)

## See where it lands

While you drag or insert, the page dims and a blue line shows exactly where the block will drop, labelled with what
happens ("Move before Marquee", "Insert before Services"). Where your grid doesn't allow that block, the cue turns red
and says "Not allowed here". No more guessing inside nested grids.

![Drop cues while dragging a block](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/drop-cues.gif)

## See every block in Layers

The Layers panel shows the whole page as a tree: sections, grid areas and the blocks inside them, named the way your
editors name them. Click to select and scroll to it, drag to reorder, lock what shouldn't move, and hide a block on one
screen size only.

![The Layers panel](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/layers-select.gif)

## Every screen size

Switch between Desktop (1920 and 1440), Tablet and Phone, in portrait and landscape. Style each size separately: smaller
sizes inherit from larger ones until you change them, and a blue dot shows what was set where.

![Previewing and styling every screen size](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/device-sizes.gif)

## One design library for the whole site

Colours, typography, spacing and radii live in one **design library**. Editors pick from it instead of typing hex codes,
so a brand change is one edit, not a hundred. Draft changes preview in the editor and go live when you publish styles,
and the library won't publish a deletion that pages still depend on.

![The design library](https://raw.githubusercontent.com/ClientCraft/visual-builder/main/media/design-library.gif)

- **Components:** turn a block into a reusable component; edit it once and every page that uses it updates.
- **Patterns:** save a group of blocks as a pattern and drop it into any page.
- **Custom code:** administrators can add site-wide CSS and JavaScript (JavaScript never runs inside the editor).

## Still 100% Umbraco

- **Umbraco's Save and publish.** The Visual Builder lives inside the document workspace; the footer, permissions,
  workflow, scheduling and version history are Umbraco's own.
- **Nothing happens behind your back.** Changes stay on the canvas until you save, and reach visitors only when you
  publish. Version history asks before replacing unsaved edits.
- **One click back.** The **Umbraco blocks** switch opens Umbraco's own Content view at any time.
- **Full screen when you want it.** Hide the backoffice chrome and edit edge to edge, with Save and publish kept at hand.

---

## Install

| | Supported |
| --- | --- |
| Umbraco | 17 (17.7.1 or later) and 18: the same package version works on both |
| .NET | 10 |
| Content | Block Grid and Block List, on any document type with a template |
| Backoffice | Desktop browsers |

**1. Add the package** to your Umbraco web project:

```bash
dotnet add package ClientCraft.VisualBuilder.Umbraco
```

**2. Switch it on** in `appsettings.json`:

```json
{
  "ClientCraft": {
    "VisualBuilder": { "ActiveByDefault": true }
  }
}
```

**3. Add one line** inside your layout's `<head>`:

```cshtml
@await Html.VisualBuilder().RenderAssets()
```

Run the site and open any page in the backoffice: the Visual Builder opens instead of the Content view. It works with
the Block Grid and Block List blocks you already have.

To turn it off and go back to Umbraco's own Content view, set this in `appsettings.json` (your content and templates
are not changed):

```json
{
  "ClientCraft": {
    "VisualBuilder": { "Enabled": false }
  }
}
```

---

## Build with AI and live data (with Client Craft)

Install the **[ClientCraft](https://www.nuget.org/packages/ClientCraft)** package (which includes the Visual Builder) to
connect the site to a Client Craft workspace:

- **Build with AI:** describe a change ("add a pricing section with three plans") and it appears on the canvas as an
  unsaved change you review, keep or undo. Nothing is saved or published until you say so. Uses your workspace's AI
  credits.
- **Client Craft data sources:** Collection blocks can list your plans, prices and products straight from Client Craft.

The Visual Builder works fully without Client Craft. These features are shown as locked until it is installed.

## What it doesn't do

- It doesn't change your document types. Your schema stays yours, in Umbraco's own Settings.
- It doesn't save or publish on its own. Umbraco's Save and Publish are the only way changes leave the editor.
- It doesn't replace Umbraco. Every page can still be edited in Umbraco's own Content view.

## Feedback and support

- Bugs and ideas: [open an issue on GitHub](https://github.com/ClientCraft/visual-builder/issues/new/choose). We read
  every one.
- What's new in each version: [releases](https://github.com/ClientCraft/visual-builder/releases).

## License

[MIT](https://github.com/ClientCraft/visual-builder/blob/main/LICENSE) © Client Craft
