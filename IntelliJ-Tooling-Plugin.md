The `intellij-plugin` module ships an IntelliJ IDEA plugin for Inventory Framework: a **live inventory preview** for `View` classes and inline `Views.rows(...)` chains, plus an inspection that flags usage of `@ApiStatus.Experimental`/`@ApiStatus.Internal` API.

###### *The plugin is development/testing only right now — it isn't published on the JetBrains Marketplace. Everything below is based on `intellij-plugin/TOOLING_SUPPORT.md` in the repo, which is the source of truth if it drifts from this page.*

## Requirements

* IntelliJ IDEA 2026.1 or newer (`pluginSinceBuild=261`).
* Works on both Java and Kotlin `View`/`Views` sources (via UAST).

## Running it

There's no installable build yet — run it straight from the repo with the IntelliJ Platform Gradle Plugin's sandbox task:

```
./gradlew :intellij-plugin:runIde
```

This launches a sandboxed IDE instance with the plugin installed, pointed at whatever project you open in it.

## Live Preview

Opening a file that contains a `View` subclass or an inline `Views.rows(...)` / `Views.type(...)` / `Views.builder()` chain gets a **Preview** tab next to the normal text editor. The standard editor-only / split / preview-only icons in the top-right switch between them; splitting shows source on the left and the rendered grid on the right.

* **Detection** — classes extending `me.devnatan.inventoryframework.View`, or inline chains rooted at `Views.rows(...)`/`Views.type(...)`/`Views.builder()`. Dumb-mode safe: it returns no match while the project is still indexing instead of throwing, and retries automatically once indexing finishes.
* **Live refresh** — re-extracts and repaints ~300ms after each edit (debounced).
* **Caret ↔ slot sync** — moving the caret highlights the slot(s) that line comes from; clicking a slot in the preview jumps the caret back to the source line that produced it.
* **Rendering** — `CHEST`-type views render on top of bundled pixel-art chest sprites (one per row count, 1–6), scaled 2x. Every other view type renders as a plain drawn grid — there's no sprite for them. Items render as a deterministic colored square with a 3-letter material abbreviation (no real item textures — see Limitations).

### What gets extracted

Config (`ViewExtractor`):

* `ViewType` from `.type(ViewType.X)` or the `Views.rows(n)` shorthand (implies `CHEST`).
* Size from `.size(n)` / `Views.rows(n)`.
* Title from `.title("literal string")`.
* `layout(...)` char grid.
* Per-type slot geometry (rows/columns/max slot count) for `CHEST`, `HOPPER`, `DROPPER`, `DISPENSER`, `FURNACE`, `BLAST_FURNACE`, `CRAFTING_TABLE`, `BREWING_STAND`, `BEACON`, `ANVIL`, `SHULKER_BOX`, `SMOKER`, `VILLAGER_TRADING`, `PLAYER`. Irregular types (e.g. furnace's 2x2 grid with only 3 real slots) are trimmed to their real slot count.

Items (`ItemExtractor`):

* `withItem(new ItemStack(Material.X))`, resolved directly or through a local variable/parameter initializer, for `slot(index, item)`, `slot(index).withItem(item)`, `firstSlot(item)`, `lastSlot(item)`, `layoutSlot(char, item)` (direct and chained-builder forms).
* `row(n)` / `firstRow()` / `lastRow()` / `column(n)` / `firstColumn()` / `lastColumn()`, both chained (`.withItem(item)`) and `BiConsumer` factory (`(pos, slot) -> slot.withItem(item)`) forms — see limitations below.
* `renderWith(...)` / `onRender(...)` render as a distinct "dynamic" marker (`?`) instead of being evaluated.

## Experimental/Internal API inspection

A local inspection (`Inventory Framework` group, enabled by default) flags any resolved reference to a declaration — or its containing class — annotated `@ApiStatus.Experimental` (weak warning) or `@ApiStatus.Internal` (error-level highlight). This is how `View`/`ViewBuilder`-wide experimental markers surface even when the individual member you called isn't itself annotated.

## Known limitations

The preview is built on **static analysis** (PSI/UAST) — it never compiles or runs your code, so anything depending on runtime state can only be approximated:

* **No real item icons.** Only the chest frame is a genuine sprite; item content is always a colored square + abbreviation. Reading real textures from a client jar the user already owns was scoped out as a follow-up, not built.
* **Nothing dynamic is evaluated.** Non-literal titles, `renderWith`/`onRender` lambdas, `displayIf`/state-driven conditions, and any item expression beyond a literal `new ItemStack(Material.X)` (directly or via a simple local variable) show as a generic placeholder.
* **`row()`/`column()`/`firstRow()`/`lastRow()`/`firstColumn()`/`lastColumn()` use a "fill the whole row/column" heuristic**, since their real effect depends on loop iteration and prior fills that aren't statically tracked. Matches the common idiom but is wrong for genuine single-slot usage.
* **`availableSlot()` and `resultSlot()` are not placed** — their position isn't statically knowable.
* **Extraction isn't scoped to a single view's methods** — it walks the whole file's UAST tree rather than precisely following `onInit`/`onFirstRender` boundaries. Only matters for files with multiple unrelated views or stray same-named calls.
* **Java and Kotlin only**, matching the languages the framework itself targets.
* **No interaction simulation** — the preview is read-only; `onClick`/`onSlotClick` are never simulated.
* **Build constraint:** the IntelliJ Platform Gradle Plugin is pinned to 2.11.0 because 2.12+ requires Gradle 9.0.0, and this repo's wrapper is on Gradle 8.14.5.

## Source

* Module: [`intellij-plugin`](https://github.com/DevNatan/inventory-framework/tree/main/intellij-plugin)
* Detailed status doc: [`intellij-plugin/TOOLING_SUPPORT.md`](https://github.com/DevNatan/inventory-framework/blob/main/intellij-plugin/TOOLING_SUPPORT.md)
