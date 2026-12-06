# Changelog

All notable changes to the Client Craft Visual Builder for Umbraco are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - Unreleased

First stable release for Umbraco 17 LTS (17.7.1 or later, below 18) on .NET 10.

### Added

- Edit the real rendered page inside the backoffice document workspace, using the site's own templates, CSS and scripts.
- Inline text editing: double-click a headline, label, paragraph or button text and type.
- Insert panel with your own Block Grid and Block List types and saved patterns, offering only blocks the grid allows.
- Drag and drop with drop cues, including "Not allowed here" where the grid refuses a block.
- Layers panel: select, reorder, lock and hide per screen size.
- Per-screen-size styles (Desktop 1920 and 1440, Tablet, Phone, portrait and landscape) with inheritance.
- Site-wide design library for colours, typography, spacing and radii, with components, patterns and administrator-only
  custom CSS and JavaScript.
- Automatic mapping of block properties to the page elements that show them.
- One-line assets helper: `@await Html.VisualBuilder().RenderAssets()`.

### Notes

- Saving and publishing use Umbraco's own Save and publish; the Visual Builder never saves or publishes on its own.
- Your document types are never changed. The package installs only its own schema.
- Build with AI and Client Craft data sources need the `ClientCraft` package and a Client Craft workspace.

## Earlier versions

`0.1.0-alpha.*` and `0.1.0-beta.1` to `0.1.0-beta.2` were public previews on NuGet.

[1.0.0]: https://github.com/ClientCraft/visual-builder/releases/tag/v1.0.0
