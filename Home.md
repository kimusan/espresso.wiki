# Welcome to the Espresso Wiki

**Espresso** is a lightweight, declarative terminal UI framework for Python inspired by Charm's **Bubble Tea**, **Lip Gloss**, and **Bubbles**.

Built purely with the **Python standard library** (zero external dependencies), Espresso brings deterministic state transitions, rich TrueColor terminal styling, and a modular component ecosystem to Python developers.

<p align="center">
  <img src="https://raw.githubusercontent.com/kimusan/espresso/main/assets/demos/demo_steaming_espresso_3a.gif" alt="Espresso Steaming Coffee Cup" width="700" />
</p>

---

## 📚 Table of Contents

| Section | Description |
| :--- | :--- |
| **[[Getting Started\|Getting-Started]]** | Requirements, installation (`pip install espressoTUI`), standalone `.pyz` runner, first TEA application, and CLI commands. |
| **[[The Elm Architecture\|The-Elm-Architecture]]** | Model-Update-View triad, `Cmd` async isolation, mouse gesture tracking, alt-screen line-diffing engine, and sub-model composition. |
| **[[Crema Styling Guide\|Crema-Styling-Guide]]** | Declarative styles, TrueColor linear/multi-gradients, border titles, ANSI word wrapping, `FlexBox`, and responsive multi-column `Grid`. |
| **[[Beans Component Catalog\|Beans-Component-Catalog]]** | Comprehensive reference for all standard UI beans with full code examples, keyboard controls, and configuration options. |
| **[[Release & Packaging\|Release-and-Packaging]]** | Package distribution formats (Wheel, sdist, universal zipapp, standalone native binaries), PyPI Trusted Publishing, and `./scripts/release.py`. |

---

## 🏛️ Ecosystem Architecture at a Glance

| Layer | Charm Equivalent | Description |
| :--- | :--- | :--- |
| **`espresso`** | `bubbletea` | **The Strong Base**: Core TEA framework, runtime event loop, raw terminal driver, command primitives, flicker-free line-diffing alt-screen renderer, SGR mouse tracking, and desktop gesture engine (`MouseGestureTracker`). |
| **`espresso.crema`** | `lipgloss` | **The Smooth Crema**: Declarative styling, box model, TrueColor (24-bit RGB), ANSI 256, borders, border titles, TrueColor linear gradients, ANSI word-wrapping, 2D layout alignment, `FlexBox`, and responsive `Grid`. |
| **`espresso.beans`** | `bubbles` | **The Flavorful Beans**: 49+ reusable UI components including MenuBar, MultiSplitter, Wizard, CardList, MeshViewer (3D rasterizer), ImageViewer (Sixel & Kitty), TextArea, GitTree, CommandPalette, BarChart, Splitter, Sliders, Form, DiffViewer, SortableList, Confetti, CodeViewer, MarkdownViewer, Tables, Viewports, and more. |
| **`espresso` CLI** | - | **The Toolkit**: Standalone developer executable for listing built-in examples, launching the interactive gallery, running scripts, and scaffolding new applications. |

---

## 🧩 Standard UI Beans

| Component | Description |
| :--- | :--- |
| **`MenuBar`** | Desktop application top menu bar with cascading dropdowns, hotkey accelerators, mnemonic `Alt+<key>` access, and mouse hover/click. |
| **`MultiSplitter`** | 3+ pane resizable layout with independent draggable dividers, min size clamping, proportional terminal scaling, and ratio equalization. |
| **`Wizard`** | Multi-step guided sequential workflow with progress breadcrumbs, validation callbacks, back-navigation state retention, and button bar. |
| **`CardList`** | High-density 2-line information cards with glyphs, tree nesting depth branches (`╰─ `), status badges, click/drag selection, and scrolling. |
| **`MeshViewer`** | Pure Python software 3D rasterizer for OBJ, STL, PLY, and GLB with Lambert/Gouraud shading, TrueColor half-blocks (`▀`), and ultra-HD Braille (`⠟`) canvas. |
| **`ImageViewer`** | Terminal graphics viewer supporting native hardware protocols (DEC Sixel, Kitty Graphics Protocol) with capability auto-detection, tmux protection, and cell fallbacks (half-blocks `▀`, Braille 2x4 dot matrix, ASCII ramps). |
| **`ArtPlayer`** | Terminal art and animation player supporting modern `.3a` and classic BBS `.ans` formats with frame controls and lifecycle events. |
| **`VirtualList`** | High-performance virtualized list feed with variable-height items, reading anchor preservation, and lazy viewport slicing. |
| **`Accordion`** | Collapsible multi-panel container wrapping child beans with single-expand or multi-expand modes, Tab focus cycling, and badges. |
| **`ScrollView`** | Scrollable container bean wrapping any child Model or text with interactive scrolling, vertical scrollbar rendering, and coordinate translation. |
| **`Spinner`** | Animated activity indicators (`DOTS`, `LINE`, `PULSE`, `POINTS`, `COFFEE`, `GLOBE`, `MOON`). |
| **`TextInput`** | Interactive text field with cursor blinking, navigation, and password masking. |
| **`Progress`** | Smooth percentage progress bars with custom styles and dynamic width scaling. |
| **`Viewport`** | Scrollable viewport for long terminal content with mouse wheel support. |
| **`Table`** | Column-formatted interactive table with row selection, headers, and pagination. |
| **`TextArea`** | Multi-line text editor with line numbering, cursor navigation, and viewport scrolling. |
| **`Help`** | Adaptive keybinding helper rendering compact single-line or full multi-column hotkey lists. |
| **`Timer`** | High-precision countdown timer driven by tick commands with formatted duration. |
| **`Stopwatch`** | High-precision stopwatch tracking elapsed time with split-second hundredths display. |
| **`Paginator`** | Pagination controller supporting bullet dots, numeric counters, and compact ranges. |
| **`Dialog`** | Modal dialog confirmation box with custom button actions and backdrop dimming. |
| **`List`** | Filterable list with real-time search query filtering, badges, and cursor selection. |
| **`FilePicker`** | Terminal filesystem browser with human-readable file sizes and extension filtering. |
| **`Prompt`** | Interactive CLI prompt suite: `SelectPrompt`, `MultiSelectPrompt`, `ConfirmPrompt`. |
| **`ToastManager`** | Transient toast notification manager with severity levels (`INFO`, `SUCCESS`, `WARN`, `ERROR`). |
| **`Tabs`** | Tab bar navigation header with styles (`PILL`, `LINE`, `BRACKET`) and numeric hotkeys. |
| **`Tree`** | Hierarchical collapsible tree view with Unicode connectors and node selection. |
| **`StatusBar`** | Responsive multi-section status bar with Left, Center, and Right priority clusters. |
| **`Metric` / `MetricGroup`** | KPI stat cards and tags with trend indicators (`UP`, `DOWN`, `NEUTRAL`) and delta metrics. |
| **`NavStack`** | Hierarchical view router with push/pop transitions, breadcrumbs, and message routing. |
| **`DatePicker`** | Interactive calendar date picker with month/year navigation and date clamping. |
| **`PipelineProgress`** | Multi-stage task execution pipeline with live status badges and execution times. |
| **`MarkdownViewer`** | Pure Python GitHub-flavored markdown viewer with code blocks, tables, and scrolling. |
| **`CodeViewer`** | Syntax-highlighted code viewer (Python, JS, Go, Rust, SQL, JSON) with cursor highlighting. |
| **`QuickFix`** | Diagnostic bottom drawer for linter issues with severity badges and view compositing. |
| **`DetailSelector`** | Dual-pane master-detail list selector with real-time preview panel. |
| **`Splitter`** | Dual-pane container (`Left \| Right` or `Top / Bottom`) with draggable divider bar. |
| **`Slider` / `RangeSlider`** | Direct-manipulation numeric slider and dual-thumb range bar with mouse dragging. |
| **`Sparkline`** | High-resolution Unicode Braille curves (4× vertical resolution) and 1D block bars. |
| **`Marquee`** | Smoothly scrolling animated text ticker with loop and bounce physics. |
| **`SortableList`** | Reorderable list supporting mouse drag-and-drop and keyboard `Space`+`Arrows`. |
| **`Spring`** | Physical damped harmonic oscillator simulation with analytical differential equation solver. |
| **`Confetti`** | 2D celebratory particle physics emitter (radial bursts, cannons, rain) with drag & gravity. |
| **`DiffViewer`** | Git diff visualizer with Unified and Split dual-pane views and intra-line word diffs. |
| **`Form` / `FormBuilder`** | Multi-field form container with validation, inline error badges, and Tab cycling. |
| **`CommandPalette`** | Spotlight search runner (`Ctrl+P` / `Cmd+P`) with recents tracking and modal overlay. |
| **`GitTree`** | Collapsible Git file tree with status badges (`[M]`, `[A]`, `[D]`, `[?]`) and branch header. |
| **`BarChart`** | Horizontal and vertical bar charts with sub-character precision and TrueColor gradients. |
