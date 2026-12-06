# Changelog

All notable changes to **Rune** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.2.1] - 2026-12-06

### Performance (Framework Algorithmic & Allocation Optimizations)
- **Markdown Render (`markdown.nox`)**: Guarded per-line ordered-list regex (`nox.regex.match`) behind leading-digit check (`is_digit_char(trimmed[0])`) and hoisted inline markdown `Style` constants to module scope.
- **CLI Option Dispatch (`cli.nox`)**: Added `O(1)` `long_index` and `short_index` dictionaries on `Command`, eliminating `O(N*M)` linear scans in `find_option_by_long()` and `find_option_by_short()`.
- **TUI Diff Painter & Buffer Swaps (`tui.nox`)**: Switched `TerminalDriver.render_diff()`, `TerminalDriver.write_raw()`, and `ScreenBuffer.to_text()` to `list[str]` + `join`, added in-place dirty-cell synchronization in `TerminalDriver.flush()` to avoid per-frame full-buffer cloning, and shared `_PLAIN_STYLE` in `Cell`.
- **Syntax Highlighting (`syntax.nox`)**: Converted `Syntax.render()` from quadratic string concatenation to `list[str]` + `join` and replaced linear `NOX_KEYWORDS` / `NOX_BUILTINS` / `TWO_CHAR_OPS` list membership checks with scalar `match` jump-table helpers.
- **Core, Progress & Table Hot Paths (`core.nox`, `progress.nox`, `table.nox`)**:
  - Cached `Style.to_ansi()` lazily and replaced `esc_code()`/`reset_code()` dynamic allocations with `_ESC_STR`/`_RESET_STR` constants.
  - Made `wrap_text()` `O(W)` via incremental `cur_w` width tracking and slice-based word splitting.
  - Switched `Console` capture buffers and `Live.update()` to `list[str]` lazy-join buffering.
  - Eliminated double `_get_cell_lines()` + `cell_width()` passes in `Table.render()` via single-pass split/width caching.

---

## [2.2.0] - 2026-12-06

### Added & Modernized (Nox `2.2.194` Stdlib Streams, Native `bytes` & Complete API Hygiene)
- **Real `stdout` / `stderr` Stream Separation (`core.nox`, `cli.nox`)**:
  - Added `err_buffer`, `write_err()`, `print_err()`, `print_err_styled()`, `get_captured_err()`, and `clear_captured_err()` on `Console` backed by `nox.os.write_stderr()` (with isolated `err_buffer` capture in tests and ANSI stripping when `supports_color == False`). `clear_captured()` clears both buffers.
  - Updated `CliApp.run()` diagnostic errors to emit via `print_err_styled` / `print_err` instead of polluting `stdout`.
- **Native `bytes` Key Decoding & Literal Highlighting (`events.nox`, `syntax.nox`)**:
  - Added `KeyDecoder.decode_bytes(raw: bytes)` supporting raw VT escape bytes and fragmented multi-byte UTF-8 chunks.
  - Updated `syntax.nox` to highlight Nox `b"..."` / `b'...'` byte string literals.
- **Complete `__all__` API Hygiene & Cleanups (`arguments.nox`, `events.nox`, `layout.nox`, `render.nox`, `tui.nox`, `cli.nox`, `tui_runtime.nox`)**:
  - Added compile-time `__all__` export declarations to constant-exporting and facade modules (taking advantage of Nox `2.2.63+`), encapsulating internal helpers such as `_utf8_seq_len`.
  - Replaced legacy `discard_*` placeholders with the Nox `_ = expr` idiom.
- **Tests, CI & Documentation**:
  - Added `tests/unit/nox22_194_test.nox` (27 total test suites) and updated `.github/workflows/ci.yml` to `NOX_VERSION: v2.2.194`.
  - Synced `NOX_LIMITATIONS.md`, `docs/capabilities.md`, `docs/api.md`, `ROADMAP.md`, `README.md`, `nox.json`, and `main.nox` to `2.2.0`.

---

## [2.1.0] - 2026-11-19

### Added & Modernized (Nox `2.2.38` Language Surface, API Hygiene & Hot-Path Tuning)
- **Scalar `match` Jump Tables (`core.nox`, `panel.nox`, `table.nox`, `widgets.nox`, `rule.nox`, `completion.nox`)**:
  - Replaced long string `if/elif` chains for color names (`resolve_color_code`, `resolve_bg_code`), border styles, alignments, and shell targets (`generate_completion`) with scalar `match` and `|` alternatives.
- **Opt-In `__all__` API Hygiene & Multiline Imports**:
  - Added compile-time `__all__` export lists across class/function modules (`core.nox`, `cli.nox`, `completion.nox`, `errors.nox`, `markdown.nox`, `panel.nox`, `progress.nox`, `prompt.nox`, `rule.nox`, `syntax.nox`, `table.nox`, `text.nox`, `tree.nox`, `tui_runtime.nox`, `widgets.nox`) so internal helpers stay encapsulated.
  - Reformatted long facade imports in `rune.nox`, `rune/tui.nox`, `rune/core.nox`, `tui.nox`, `tui_runtime.nox`, and `cli.nox` to multiline `from ... import (...)` syntax.
- **Error Cause Chaining & Nox 2.2 Syntax Highlighting (`prompt.nox`, `syntax.nox`)**:
  - Preserved underlying `TerminalError` causes in `prompt_password()` via `raise PromptError(...) from err`.
  - Updated `syntax.nox` `NOX_KEYWORDS` (`enum`, `global`, `nonlocal`), `NOX_BUILTINS` (`pow`, `hex`, `oct`, `bin`, `sum`, `enumerate`, `zip`, `min`, `max`, `abs`, `round`, `sorted`, `repr`), and raw/f-string prefix literal (`r"..."`, `f"..."`) lexing.
- **Performance & Capabilities Alignment (`core.nox`, `completion.nox`, CI/Docs)**:
  - Added pure-ASCII printable fast-path to `cell_width()` (7x faster 1,000-row table benchmark: `14 ms -> 2 ms` on `noxc 2.2.38`) and slice-based scanning to `sanitize_shell_str()`.
  - Updated `.github/workflows/ci.yml` to `NOX_VERSION: v2.2.38` with `--strict-spawn-shared` and `noxc sbom` verification.
  - Updated `NOX_LIMITATIONS.md` & `docs/capabilities.md` for `nox.terminal.write_raw` Windows/pipe support and `nox.signal` Windows console events (`SIGINT`/`SIGTERM`/`SIGHUP`).
- **Tests**:
  - Added [tests/unit/nox22_surface_test.nox](tests/unit/nox22_surface_test.nox) verifying scalar `match`, ASCII + NFC `cell_width()`, multi-resource `with`, `syntax.nox` 2.2 tokens, and `nox.os.environ()` (26 total test suites).

---

## [2.0.1] - 2026-11-15

### Fixed
- CLI modules import `rune.core`, `rune.arguments`, `rune.options`, and `rune.errors`, so another package can `import rune.cli`. Facades under `rune/` keep those names working when Rune itself is the program being compiled.

## [2.0.0] - 2026-11-15

### Added & Modernized (Path B: Nox `2.1` Language, Performance & API Release)
- **Strongly-Typed Enums & Exhaustive `match` (`arguments.nox`, `options.nox`, `cli.nox`, `events.nox`, `layout.nox`)**:
  - Added `ArgType` (`Str`, `Int`, `Float`, `Bool`) + `arg_type_name()`, `EventKind` (`Key`, `Tick`, `Resize`), `Direction` (`Vertical`, `Horizontal`), and `ConstraintKind` algebraic enum (`Length`, `Percentage`, `Ratio`, `Min`, `Max`) with compile-time exhaustive `match` dispatch.
  - Replaced legacy integer constraint tags (`CONSTRAINT_*`) with `ConstraintKind` (see [docs/migration.md](docs/migration.md)); preserved `TYPE_*`, `EVENT_*`, and `DIRECTION_*` constant aliases for smooth upgrades.
- **`@dataclass` / `@derive` Value Types & `@property` Accessors**:
  - Added `@dataclass @derive("copy", "order") class Size`, `@dataclass @derive("copy") class Padding` + `Rect.inner_padding(Padding)`, and `@dataclass @derive("copy") class TreeItem`.
  - Added `@property` accessors: `ConsoleOptions.is_plain`, `Task.done`, `Task.ratio`, `Rect.right`, `Rect.bottom`, `Rect.bounds`, `Rect.empty`, `Constraint.is_fixed`, `Frame.bounds`, `Frame.is_clipped`, `TerminalSession.is_open`, `TerminalSession.is_raw`.
- **RAII Context Managers (`with` / `__del__`), Variadic `*args` & `yield` Generators**:
  - Added `__enter__`, `__exit__`, and `__del__` cleanup to `TerminalSession` (`tui_runtime.nox`) and the new `Live` display controller (`progress.nox`).
  - Added variadic `*args` helpers `Console.print_items(*items)`, `Table.add_cells(*cells)`, `Layout.add_constraints(*items)`, and `Layout.split_constraints(area, *items)`.
  - Added lazy `yield` iterators `track()`, `track_range()`, `Tree.walk()`, and `ScreenBuffer.iter_cells()`.
- **Slice/Zero-Allocation Hot Paths & Pure-Zig `nox.regex`**:
  - Optimized `core.nox` (`strip_ansi`, `sanitize_ansi`), `syntax.nox` (`highlight_line`), and `markdown.nox` (`format_inline_markdown`, `nox.strings.repeat`) to slice-based scanning and plain-text fast paths.
  - Replaced manual ordered-list index scanning in `markdown.nox` with `nox.regex.match("^([0-9]{1,4}\\. )(.*)$", trimmed)`.
- **Tests, Packaging & Documentation**:
  - Added `tests/unit/modern_v2_test.nox` (25 total test suites) and bumped `nox.json` & `main.nox` to `2.0.0`.
  - Updated `docs/migration.md`, `docs/api.md`, `README.md`, and `ROADMAP.md` for `2.0.0`.

---

## [1.5.0] - 2026-11-15

### Added & Integrated (Path A: Nox `v2.1.186` Stdlib & Live Terminal Runtime)
- **Live Terminal Capabilities & Unbuffered I/O (`core.nox`, `tui.nox`)**:
  - `detect_console_options()` now queries `nox.terminal.get_capabilities()`, `nox.terminal.get_size()`, and `nox.terminal.is_tty(1)` with full `color_depth` (`0`/`16`/`256`/`16777216`) and `supports_truecolor` support while honoring `NO_COLOR`, `CLICOLOR_FORCE`, `TERM=dumb`, `CI`, and Windows fallbacks.
  - `Console.write()` and `TerminalDriver.write_raw()` now write directly without trailing newlines using `nox.terminal.write_raw()` and `nox.terminal.flush()`.
- **Live Interactive TUI Session & Signal Safety (`tui_runtime.nox`, `events.nox`)**:
  - Added `TerminalSession` wrapping ref-counted `nox.terminal.enable_raw_mode()` / `disable_raw_mode()` and emergency `restore_state()`, safely guarded for non-TTY and Windows `TerminalError`.
  - Upgraded `AppRunner.run_interactive()` with cooperative `nox.terminal.poll_input()`, non-blocking `read_raw(256)` draining, `nox.terminal.get_size()` live resize polling (`ResizeEvent`), and `nox.signal` (`sigint`, `sigterm`) clean shutdown.
  - Upgraded `KeyDecoder` with UTF-8 byte-level buffering (`nox.strings.byte_len`, `byte_at`, `nox.bytes.str_from_list`) so partial multi-byte UTF-8 sequences split across `read_raw()` chunks reassemble cleanly without corruption, plus `Ctrl+Space` (`\x00`) handling.
- **Echo-Suppressed Passwords & Monotonic Progress (`prompt.nox`, `progress.nox`)**:
  - Implemented real TTY echo suppression in `prompt_password()` using `nox.terminal.set_echo(False)` inside `try ... finally`, while raising `PromptError` / `NonInteractiveError` safely on non-TTY or unsupported Windows consoles.
  - Migrated `Task` and `ProgressBar` timing to `nox.time.monotonic_ns()`, eliminating NTP wall-clock skew in ETA and rate throttling.
- **Unicode NFC & Turkish Casing (`core.nox`)**:
  - Integrated `nox.unicode.normalize(..., "NFC")` into `cell_width` and exposed `normalize_text`, `upper_tr`, and `lower_tr`.
- **Property-Based Fuzzing & Packaging (`nox.property`, `nox.json`)**:
  - Added `tests/unit/terminal_runtime_test.nox` and `tests/unit/property_fuzz_test.nox` (`ScreenBuffer` invariants, fragmented UTF-8/CSI `KeyDecoder`, `sanitize_ansi`, `wrap_text`, `CliApp.parse`).
  - Added `"source": "nox"` to `nox.json` and updated CI `NOX_VERSION` to `v2.1.186`.

---

## [1.4.5] - 2026-10-27

### Fixed & Hardened (GPT 5.6 Audit Hardening for Atomic Cell Transactions & Invariant Validation)
- **[P1] Atomic Cell Transaction Model (`ScreenBuffer.set`)**:
  - Implemented pre-flight transaction verification for all writes. If writing to a cell would orphan an external wide-character or modify a continuation cell outside `clip_rect`, the operation is cleanly rejected without side effects.
  - Guarantees both invariants simultaneously:
    1. Cells outside `clip_rect` are never modified.
    2. Buffer never contains half-written or orphaned wide characters.
- **[P1] Explicit Invariant Verification (`ScreenBuffer.validate_invariants`)**:
  - Added programmatic integrity validator ensuring every `width == 2` cell is followed by a `width == 0` cell, and every `width == 0` cell is preceded by a `width == 2` cell.
- **[Docs] Expanded `NOX_LIMITATIONS.md`**:
  - Added byte-based input specifications (`read_raw -> bytes`) for fragmented multi-byte UTF-8 sequences.
  - Added `TerminalSession` object pattern and `restore_state()` for robust nested terminal cleanup.
  - Added `get_capabilities()` API specification.

---

## [1.4.4] - 2026-10-26

### Fixed & Hardened (GPT 5.6 Audit Hardening for Boundary Atomization, Scoped Clips, and Single-Tick Accounting)
- **[P1] External Wide Character Boundary Preservation (`ScreenBuffer.set`)**:
  - `ScreenBuffer.set()` now strictly verifies that neighbor cells (`x - 1`, `x + 1`, `x + 2`) are inside `clip_rect` before atomizing or clearing them.
  - Characters residing outside the active clipping rectangle are 100% immutable and guaranteed never to be mutated or cleared by drawing operations occurring within an adjacent clipped container.
- **[P1] Scoped Clip Stack & Frame Try-Finally Protection**:
  - `AppRunner.render_frame()` now guarantees `frame.clear_clip()` in a strict `try ... finally` block, ensuring that any unhandled exception during `app.view(frame)` or widget drawing cannot leave orphaned clip rectangles in the buffer.
  - Added `Frame.with_clip(rect)` fluent helper for scoped child rendering.
- **[P1] Single-Tick Accounting in Event Loop (`AppRunner.run_interactive`)**:
  - Removed duplicate `check_esc_timeout` invocation in the interactive loop. Tick events now advance timeout counters exactly once per frame tick, preventing escape sequences from triggering premature timeouts.

---

## [1.4.3] - 2026-10-26

### Fixed & Hardened (GPT 5.6 Audit Hardening for Left-Clipping, Unicode Straddles, Clip Stacks, and Escape Delays)
- **[P1] Left-Clipping Character Offset Alignment (`ScreenBuffer.write_string`)**:
  - Fixed an offset bug where text starting to the left of the active `clip_rect` shifted its starting coordinate without skipping the preceding characters.
  - Characters whose virtual column spans fall strictly before `clip_rect.x` are accurately skipped based on their display cell width (`char_width`).
  - For string `"ABCDEFGHIJ"` starting at `x=0` with `clip_rect = Rect(5, y, 5, 1)`, columns 5..9 now display `"FGHIJ"` instead of shifted prefix `"ABCDE"`.
- **[P1] Wide Character Boundary Straddling & Clipping Integrity (`ScreenBuffer.set`)**:
  - Wide 2-cell Unicode characters (e.g. CJK `界`, emojis) now verify that BOTH cell `x` and continuation cell `x + 1` fall strictly within the active `clip_rect`.
  - If a wide character straddles the right clipping boundary, `ScreenBuffer.set` writes a clean space `" "` at `x` and completely avoids writing into `x + 1`, eliminating boundary leaks into adjacent panes.
  - If a wide character straddles the left clipping boundary in `write_string`, a blank space is placed at `clip_rect.x` to prevent orphaned half-glyphs.
- **[P1] Nested Clip Stack Engine (`push_clip` / `pop_clip`)**:
  - Added hierarchical 2D clipping support via `ScreenBuffer.push_clip(rect)` and `ScreenBuffer.pop_clip()`, mirrored on `Frame`.
  - Pushed rectangles are automatically intersected with parent clipping regions, guaranteeing child widgets can never escape their parent containers.
- **[P1] Deterministic Escape Delay Timing (`AppRunner.check_esc_timeout`)**:
  - Isolated trailing `ESC` keys are no longer prematurely flushed on immediate `process_input_queue()` calls.
  - Added configurable `esc_timeout_ms: int = 50` and elapsed time tracking. Trailing escape sequences split across chunks (e.g. `ESC` followed by `[A`) seamlessly complete without generating spurious standalone `ESC` events.
  - Standalone `ESC` keys flush only after the 50ms escape delay expires or upon explicit flush.

---

## [1.4.2] - 2026-10-26

### Added & Hardened (GPT 5.6 Audit Hardening for Event Batching, Global Clipping, and Robust Setup)
- **[P1] Event Batching in `AppRunner`**:
  - `process_input_queue()` now processes all pending queued events in batch by invoking `app.update(ev)` sequentially and executing a single `render_frame()` at the end of the batch. This eliminates redundant frame redraws when processing high-volume keystroke or stream bursts.
- **[P1] Global 2D Clipping Engine (`ScreenBuffer.set_clip` / `Frame.set_clip`)**:
  - Added native clipping rectangle support to `ScreenBuffer` (`clip_rect: Rect | None`).
  - `set()`, `write_string()`, and `fill_rect()` strictly respect the active clipping rectangle. Content originating from any widget (`TableWidget`, `Tabs`, `Paragraph`, etc.) is guaranteed never to spill outside its designated bounding area.
- **[P1] Automatic ESC Timeout & Buffer Bounds in `KeyDecoder`**:
  - Isolated trailing `ESC` keys are automatically flushed and enqueued on frame tick.
  - Buffer length cap prevents runaway allocations on malformed escape sequences.
- **[P0] Complete Terminal Setup Protection**:
  - `enter_alt_screen()` and `hide_cursor()` now reside inside the guaranteed `try ... finally` block, ensuring `restore()` executes under all circumstances.

---

## [1.4.1] - 2026-10-26

### Fixed & Hardened (GPT 5.6 Audit Hardening for TUI Runtime & Widgets)
- **[P0] Guaranteed Terminal State Restoration (`try ... finally`)**:
  - `AppRunner.run_interactive()` is now wrapped in a strict `try ... finally: self.driver.restore()` block. Even in the event of an uncaught exception, runtime panic, or early loop break in application code, the terminal is guaranteed to restore normal screen buffers and reveal the cursor.
- **[P0] Input Queue & Keyboard Buffering (`InputQueue`)**:
  - Added `input_queue: list[Event]` to `AppRunner`.
  - Added `queue_event()`, `queue_key()`, and `queue_raw()` methods to enqueue synthetic or streamed input.
  - Added `process_input_queue()` which drains pending user/stream events before ticking.
- **[P1] Stateful Fragmented Key Decoder (`KeyDecoder.feed`)**:
  - `KeyDecoder` now buffers incoming partial byte streams. Fragmented escape sequences (e.g. `ESC [` followed in a later read by `A`) are retained in the buffer and completed across chunks without dropping or misinterpreting keystrokes. Added `flush()` to handle isolated trailing `ESC` keys.
- **[P1] Frame Auto-Clearing (`auto_clear = True`)**:
  - `AppRunner` now defaults to `auto_clear = True`, resetting `current_buffer` at the beginning of each frame. Diff rendering ensures only modified cells are transmitted to the terminal, eliminating ghost artifacts from previously rendered shorter text.
- **[P1] Robust Widget Boundary Clipping**:
  - `Block.render()` now strictly clamps the title width to `(area.x + area.width - 1) - t_x`, preventing oversized titles from overwriting the top-right corner character.
  - `Paragraph.render()` now clips lines to `(area.x + area.width) - col`, preventing right-aligned and centered text from spilling past the bounding box.
- **[P1] Layout Constraint Solver Bounds & Max Cap**:
  - `CONSTRAINT_MAX` now clamps to `min(available_size, c.val1)` and does not expand past its cap when excess space is distributed.
  - Spacing bounds ensure child rects never spill outside the parent `target_area`.

---

## [1.4.0] - 2026-10-26

### Added (Phase 10: Event Loop & Interactive App Runner)
- **`events.nox` — Terminal Event Engine**:
  - `KeyEvent`: Encapsulates key strokes with modifiers (`ctrl`, `alt`, `shift`), `matches(pattern)` check, and canonical `to_str()` format (`"ctrl+c"`, `"alt+x"`, `"up"`, etc.).
  - `TickEvent`: Monotonic timer event carrying `delta_ms` interval for telemetry updates and frame animation.
  - `ResizeEvent`: Terminal geometry change notifications carrying new `width` and `height`.
  - `Event`: Unified event wrapper with type discrimination (`EVENT_KEY`, `EVENT_TICK`, `EVENT_RESIZE`), convenience helpers (`is_key()`, `is_ctrl()`, `is_tick()`, `is_resize()`).
  - `KeyDecoder`: ANSI VT escape sequence parser decoding raw terminal byte streams into typed `KeyEvent`s:
    - Arrow keys: Up (`\x1b[A`), Down (`\x1b[B`), Right (`\x1b[C`), Left (`\x1b[D`).
    - Modified keys: Ctrl+Up (`\x1b[1;5A`), Shift+Down (`\x1b[1;2B`), Alt+Key (`\x1b<c>`).
    - Navigation keys: Home (`\x1b[H`), End (`\x1b[F`), PageUp (`\x1b[5~`), PageDown (`\x1b[6~`), Insert (`\x1b[2~`), Delete (`\x1b[3~`).
    - Function keys: F1..F4 (SS3 `\x1bOP`..`\x1bOS`), F5..F12 (CSI `\x1b[15~`..`\x1b[24~`).
    - Control characters: Ctrl+A..Ctrl+Z (`chr(1)`..`chr(26)`), Tab (`\t`), Enter (`\n`/`\r`), Backspace (`\x7f`).
- **`tui_runtime.nox` — Elm/Bubbletea-style Application Architecture**:
  - `Frame`: Drawing surface wrapper around `ScreenBuffer`, exposing `size() -> Rect`, `write_string()`, and `fill_rect()`.
  - `TuiApp`: Base class for interactive terminal applications defining lifecycle hooks:
    - `init()`: Called before the first frame.
    - `update(event: Event) -> bool`: State transition function. Returns `True` to keep running, `False` to exit. Handles `q`, `Ctrl+C`, `Esc` by default.
    - `view(frame: Frame) -> None`: Pure render function drawing UI to the frame.
  - `AppRunner`: Application execution engine:
    - `step(event: Event) -> bool`: Dispatches a single event, calls `update()`, renders via `view()`, and flushes diff to terminal.
    - `run_event_stream(event_list: list[Event]) -> int`: Deterministic headless event runner for automated testing, scripting, and CI environments.
    - `run_interactive(max_frames: int = -1)`: Interactive loop managing alt-screen buffer (`\x1b[?1049h`), cursor hiding (`\x1b[?25l`), `nox.time` monotonic tick scheduling, and guaranteed cleanup restoration via `driver.restore()`.
- **Test Suite**:
  - Added `tests/unit/tui_app_test.nox` (22 passing test suites total).
- **Example**:
  - Added `examples/tui_dashboard.nox` demonstrating an interactive full-screen cloud monitor with live telemetry ticks, keyboard navigation, and tab switching.

---

## [1.3.0] - 2026-10-26

### Added (Phase 9: Declarative TUI Widgets)
- **`Block` Widget (`rune.tui` / `widgets.nox`)**:
  - Container box with customizable border styles (`"rounded"`, `"square"`, `"double"`, `"ascii"`, `"none"`).
  - Title positioning with alignment support (`"left"`, `"center"`, `"right"`).
  - Automatic inner area calculation via `block.inner(area)` for nested widget rendering.
- **`Paragraph` Widget**:
  - Multiline text rendering with automatic wrapping or raw newline splitting.
  - Text alignment (`"left"`, `"center"`, `"right"`) and vertical scroll offset support.
- **`Gauge` Widget**:
  - Visual progress bar / meter (0%..100%) with fill character (`"█"`), track character (`"─"`), and centered label.
  - Boundary value clamping (negative values clamp to 0%, over-100% clamp to 100%).
- **`Tabs` Widget**:
  - Interactive tab bar header with active tab highlighting (`[Tab Name]`), inactive tab styling, and configurable separators (`"│"`).
- **`ListItem` & `ListWidget`**:
  - Selectable vertical list of items.
  - Navigation helpers: `select(index)`, `select_next()`, `select_prev()` with cyclic wrap-around.
  - Active selection indicator pointer (`"► "`) and unselected item indentation alignment.
- **`TableWidget`**:
  - Structured 2D table grid with customizable headers, column widths, separator rule, and data rows.
  - Selected row highlighting and vertical scroll offset.
- **`HelpBar` Widget**:
  - Footer keybinding shortcuts bar (`key` + `description`), with customizable separators and styling.
- **`ScreenBuffer.to_text()`**:
  - Utility method converting a 2D screen buffer into a newline-separated plain text string for snapshot testing, logging, and inspection.
- **Test Suite**:
  - Added `tests/unit/tui_widgets_test.nox` (21 passing test suites total).
- **Example**:
  - Added `examples/tui_widgets_demo.nox` featuring a comprehensive 80x24 multi-pane terminal dashboard combining `Layout`, `Block`, `Tabs`, `Gauge`, `ListWidget`, `TableWidget`, and `HelpBar`.

---

## [1.2.0] - 2026-10-26

### Added (Phase 8: Geometry & Flex Layout Engine)
- **`Rect` Class (`rune.tui`)**:
  - 2D rectangular bounding box representing terminal UI coordinates: `Rect(x, y, width, height)`.
  - Methods: `area()`, `is_empty()`, `contains(px, py)`.
  - Margin helpers: `inner(margin)` for uniform margin inset and `inner_xy(margin_x, margin_y)` for differential margin insets.
  - Set geometry: `intersection(other)` for finding overlapping areas and `union(other)` for computing bounding boxes.
- **`Constraint` Class & Helpers**:
  - `length_constraint(n)`: fixed cell dimension (e.g. 3 rows for a header).
  - `percentage_constraint(p)`: percentage of parent available size (0%..100%).
  - `ratio_constraint(num, den)`: exact fractional width/height allocation.
  - `min_constraint(n)`: flexible dimension with minimum size guarantee.
  - `max_constraint(n)`: flexible dimension with maximum size cap.
- **`Layout` Class**:
  - Flex constraint solver dividing parent `Rect` into child chunks along `DIRECTION_VERTICAL` or `DIRECTION_HORIZONTAL`.
  - Automatic margin inset and inter-chunk spacing (`set_margin()`, `set_spacing()`).
  - Deterministic remainder distribution: eliminates 1-cell rounding errors and pixel/cell gaps.
  - Handles nested layouts (grids, matrices, split sidebars, multi-column dashboards).
- **Test Suite**:
  - Added `tests/unit/tui_layout_test.nox` (20 passing test suites total).
- **Example**:
  - Added `examples/tui_layout_demo.nox` demonstrating nested multi-pane grid layout.

---

## [1.1.0] - 2026-10-26

### Added (Phase 7: Terminal Screen Driver & Virtual Buffer)
- **`rune.tui` Module**:
  - Introduced the dedicated Full-Screen Terminal User Interface module.
- **`Cell` Class**:
  - Models an individual terminal display cell with character glyph, visible cell width (1 or 2), and associated `Style`.
  - Includes `is_same()`, `clone()`, and `reset()`.
- **`ScreenBuffer` Class**:
  - 2D character cell matrix for off-screen rendering.
  - Bounds-checked `get()`, `set()`, `fill_rect()`, `clear()`, `clone()`, and `resize()`.
  - `write_string()` supporting automatic wide-character (CJK/Emoji) 2-cell allocation and placeholder positioning.
- **`TerminalDriver` & `MockTerminalDriver`**:
  - Alternate screen buffer management: `enter_alt_screen()` (`\x1b[?1049h`), `leave_alt_screen()` (`\x1b[?1049l`).
  - Cursor control: `hide_cursor()` (`\x1b[?25l`), `show_cursor()` (`\x1b[?25h`), `move_cursor(row, col)` (`\x1b[{r};{c}H`).
  - Screen operations: `clear_screen()` (`\x1b[2J\x1b[H`), `clear_line()` (`\x1b[2K`).
  - Double-buffering & Diff-based painter: `render_diff()` and `flush()`. Compares `current_buffer` and `previous_buffer`, emitting minimal ANSI commands and localized cursor jumps to eliminate screen flicker.
  - Restoration guarantee: `restore()` ensures the cursor is restored and alternate screen exited safely on errors or exit.
  - `MockTerminalDriver` for headless testing and ANSI escape sequence stream capture.
- **Test Suite**:
  - Added `tests/unit/tui_buffer_test.nox` (19 passing test suites total).
- **Example**:
  - Added `examples/tui_buffer_demo.nox` demonstrating double-buffered diff rendering.

---

## [1.0.1] - 2026-10-26

### Security & Hardening Fixes
- **ANSI Sanitization & Line Spoofing Protection (P0)**:
  - `sanitize_ansi()` now drops standalone `\r` (carriage return) characters to prevent terminal line overwrite and status spoofing; `\r\n` sequences are safely normalized to `\n`.
  - Added stripping of C1 control codes (code points 128 through 159) to prevent 8-bit terminal control injections.
  - Refactored `strip_ansi()` and `sanitize_ansi()` from byte indexing to Unicode scalar `ord(s[i])` indexing.
- **Unicode Terminal Display Cell Width (P1)**:
  - `char_width()` and `cell_width()` now accurately compute display cell counts matching standard terminal behaviour:
    - CJK Unified Ideographs, Hangul, Fullwidth punctuation, and Katakana/Hiragana return width 2 (`界`, `你`, `好`).
    - Standard emojis, pictographs, and symbols return width 2 (`🙂`, `🦀`, `☀️`).
    - Combining diacritical marks (U+0300..U+036F), zero-width joiners (ZWJ), non-joiners (ZWNJ), and variation selectors return width 0.
    - Standard Latin, numbers, and basic symbols return width 1 (`A`, `é`).
  - `truncate()` and `wrap_text()` updated to respect display cell widths instead of naive code point counts.
- **Consistent Non-Interactive Prompt Behavior (P1)**:
  - `prompt_int()` now strictly raises `NonInteractiveError` when invoked in non-interactive/CI environments without an explicit default value (preventing silent 0 or min_val fallback).
  - `select_choice()` and `select_multiple()` now strictly raise `NonInteractiveError` in non-interactive/CI environments when required selections lack explicit defaults.
- **Color Validation & SGR Safety (P1)**:
  - `color_rgb()`, `bg_rgb()`, `color_256()`, and `bg_256()` clamp integer components to `0..255`.
  - `hex_to_rgb()` and `hex_to_bg_rgb()` strictly validate all 6 hex digits, rejecting invalid strings instead of falling back to 0.
  - Semicolon-separated custom SGR parameters in `resolve_color_code()` are checked against `_is_safe_sgr_params()` to prevent escape sequence parameter injection.
- **Progress Task Boundary Enforcement (P1)**:
  - `Task.update()` and `Task.advance()` clamp completed values to `>= 0`.
  - `Task.percentage()` clamps percentage between 0% and 100%.
- **Documentation Parity (P2)**:
  - Synchronized the executive dashboard table at the top of `ROADMAP.md` to reflect all completed milestones.
- **Test Suites**:
  - Added `tests/unit/security_hardening_test.nox` (18 passing test suites total).

---

## [1.0.0] - 2026-10-26

### Production Release — 1.0.0 General Availability
- **API Stability Freeze**: All public signatures across `rune.core`, `rune.render`, `rune.progress`, `rune.prompt`, and `rune.cli` are stable and contractual.
- **Rich + Click + Typer Unified Framework**: Full feature set delivered with zero native C dependencies, 100% pure statically typed Nox.
- **Verification**: 17 comprehensive test suites passing green across unit, integration, benchmark, and snapshot testing.
- **Documentation**: Complete API documentation in `docs/api.md`, architecture guide in `docs/architecture.md`, roadmap tracking in `ROADMAP.md`, and 5 compiling examples in `examples/`.

---

## [0.9.0] - 2026-10-26

### Added
- **Cross-Platform & Windows VT Mode Detection (`rune.core`)**:
  - `detect_console_options()` audited for Windows console hosts.
  - Automatically identifies modern Windows Terminal (`WT_SESSION`), ConEmu (`ConEmuANSI`), and `ANSICON` environments.
  - Graceful ASCII & plain-text fallback on legacy Windows Command Prompt hosts lacking VT support.
- **Deterministic Golden Snapshot Testing (`tests/snapshot/`)**:
  - `tests/snapshot/snapshot_test.nox` covering byte-exact golden snapshots for Unicode & ASCII tables, rounded panels, centered rules, CLI `--help` pages, and choice error diagnostics.
- **Monochrome & Screen Reader Accessibility**:
  - Verified structure, labels, and borders ensure complete clarity without requiring color vision.

---

## [0.8.0] - 2026-10-26

### Added
- **Performance Benchmark Suite (`benchmarks/`)**:
  - `benchmarks/bench_table.nox`: benchmarks table layout performance up to 1,000 rows (sub-3ms execution).
  - `benchmarks/bench_cli.nox`: benchmarks CLI argument parsing up to 1,000 options (sub-2ms execution).
  - `benchmarks/bench_render.nox`: benchmarks syntax highlighting (800 lines), markdown parsing (700 lines), and tree layout (1,000 nodes).
  - `benchmarks/run_benchmarks.nox`: unified runner executing all benchmarks and presenting results in a live Rune table.
- **Allocation Bounds Enforcement**:
  - Table column count capped at 100 to prevent denial-of-service via huge dimension allocations.
  - Table padding clamped within [0, 20].
  - Tree rendering bounded to 10,000 nodes to prevent memory exhaustion and recursion hangs.
- **Test Suites**:
  - `tests/unit/benchmark_test.nox` verifying dimension limits and bounds enforcement.

---

## [0.7.0] - 2026-10-26

### Added
- **Shell Autocompletion (`rune.cli`)**:
  - `generate_bash_completion(cmd: Command) -> str`: generates Bash completion script using `compgen`, extracting subcommands, subcommand aliases, options, and option choices.
  - `generate_fish_completion(cmd: Command) -> str`: generates native Fish completion script with subcommands, descriptions, short/long flags, and `-a` choice arguments.
  - `generate_zsh_completion(cmd: Command) -> str`: generates Zsh completion script with `_arguments` and `_describe` commands.
  - `generate_completion(cmd: Command, shell: str) -> str`: unified completion dispatcher for `bash`, `fish`, and `zsh`.
  - `sanitize_shell_str(s: str) -> str`: sanitizes all shell identifiers and text to prevent command injection vulnerabilities.
- **Unit Tests**:
  - `tests/unit/completion_test.nox` covering Bash, Fish, Zsh script generation, subcommand extraction, option choices, and shell injection protection.

---

## [0.6.0] - 2026-10-26

### Added
- **Syntax Highlighting (`rune.render`)**:
  - `Syntax(code, language, line_numbers, start_line)`: fast, pure Nox lexical scanner for syntax highlighting.
  - Highlights language keywords (`def`, `class`, `return`, `if`, etc.), builtins/types (`int`, `str`, `list`, etc.), string literals, numbers, comments, and operators.
  - Optional line numbering with customizable start line and padded gutter (`│` / `|`).
  - `highlight_code(code, language, line_numbers, options) -> str`.
- **Terminal Markdown (`rune.render`)**:
  - `Markdown(content)`: terminal markdown renderer supporting headings (`#`, `##`, `###`), bulleted and numbered lists, blockquotes (`>`), horizontal rules (`---`), and inline styling (bold, italic, code).
  - Code blocks (```` ```nox ````) rendered inside styled panels with syntax highlighting.
  - Full plain-text and ASCII fallback when ANSI color or Unicode is absent.
  - `render_markdown(content, options) -> str`.
- **Test Suites**:
  - `tests/unit/syntax_test.nox`: tests tokenization, line numbers, ASCII fallback, color stripping, and ANSI injection sanitization.
  - `tests/unit/markdown_test.nox`: tests headings, lists, blockquotes, code blocks, rules, and plain/ASCII fallback.

---

## [0.5.0] - 2026-10-26

### Added
- **Validated Integer Input (`prompt_int`)**:
  - `prompt_int(question, default_val, min_val, max_val, max_retries, console)`: validates integer format with whitespace trimming.
  - Range validation with `min_val` and `max_val` bounds checks.
  - Interactive retry loop with clear error feedback, bounded by `max_retries` before raising `PromptError`.
- **Multi-Select Prompt (`select_multiple`)**:
  - `select_multiple(question, choices, default_selected, console)`: allows selecting zero, one, or multiple items.
  - Accepts comma-separated numbers (e.g. `1, 3`), exact item names, or keyword `all`.
  - Gracefully falls back to `default_selected` when enter is pressed without input.
- **Unit Tests**:
  - `tests/unit/prompt_advanced_test.nox` testing numeric range validation, retry logic, and multi-selection parsing.

---

## [0.4.0] - 2026-10-26

### Added
- **Monotonic ETA & Transfer Speed Math (`rune.progress`)**:
  - `Task.speed() -> float`: calculates items/bytes per second.
  - `Task.eta_seconds() -> int` and `Task.format_eta() -> str`: safe, division-by-zero guarded remaining time estimate.
  - `format_duration(seconds: int) -> str`: formats seconds as `mm:ss` or `hh:mm:ss`.
  - `format_bytes(bytes: int) -> str`: formats byte counts into `B`, `KB`, `MB`, `GB`.
- **Terminal Rate Limiter (`ProgressBar.should_render`)**:
  - `ProgressBar.min_interval_ms: int` (default 50ms): bounds terminal redraws to prevent CPU & stdout flooding.
- **Multi-Task Live Progress Display**:
  - `ProgressBar.render_all(options, show_eta)`: renders all registered tasks in a single unified block with percentage, progress bar, ETA, and elapsed time upon completion.
- **Test Suites**:
  - `tests/unit/progress_live_test.nox` covering duration formatting, byte formatting, ETA calculation, multi-task layout, and rate limiting logic.

---

## [0.3.0] - 2026-10-26

### Added
- **Choices & Enum Validation (`rune.cli`)**:
  - `choices: list[str]` validation on `Option` and `Argument`.
  - Automatically rejects disallowed inputs with exit code 2 and lists valid options in error messages.
  - Automatically formats allowed choices in `--help` output: `[choices: val1, val2]`.
- **Environment Variable Sourced Defaults**:
  - `Option.env_var: str`: binds an environment variable to fallback when option is absent on CLI.
  - Strict precedence order: `CLI argument > Environment variable > Declared default`.
  - Displays `[env: VAR_NAME]` in `--help`.
- **Clustered Short Boolean Flags**:
  - Cluster short flags (e.g. `-xvf` automatically expands to `-x`, `-v`, `-f`).
- **Repeated / Multiple Options**:
  - `Option.multiple: bool`: allows repeated option invocations (e.g. `--include dir1 --include dir2`).
  - `CliContext.get_list(name: str) -> list[str]` retrieves all accumulated values.
- **Secret Option Redaction**:
  - `Option.is_secret: bool`: masks default values in `--help` as `[default: ******]` and prevents leaking in diagnostics.
- **Command & Subcommand Aliases**:
  - `Command.add_alias(alias: str)` allows defining command shortcuts (e.g. `git ci` -> `commit`).
  - Displays aliases in `--help` commands list: `commit (ci, co)`.
- **Test Suites**:
  - `tests/unit/cli_advanced_test.nox` covering choices, env vars, clustered flags, repeated options, secrets, and aliases.

---

## [0.2.0] - 2026-10-26

### Added
- **Text & Span Composition (`rune.text`)**:
  - `Span` model associating styled text segments.
  - `Text` container supporting fluent chaining (`append()`), multi-span rendering, and accurate visible cell width calculation.
- **Extended Color Palettes (`rune.core`)**:
  - ANSI 256-color support (`color_256`, `bg_256`).
  - 24-bit Truecolor RGB support (`color_rgb`, `bg_rgb`).
  - Hex color code resolution (`#RRGGBB` via `hex_to_rgb` and `hex_to_bg_rgb`).
- **Layout & Wrapping Utilities (`rune.core`)**:
  - `wrap_text(s, max_width)`: word-aware paragraph wrapping with hard splitting of oversized words.
  - `truncate(s, max_width, ellipsis)`: width-aware string truncation with customizable ellipsis.
  - Dynamic terminal dimension discovery from `COLUMNS` and `LINES` environment variables.
- **Table Multiline & Wrapped Rendering (`rune.table`)**:
  - Multiline cell support (`\n` in cell values).
  - Configurable `Column.max_width`: wraps cell contents automatically to fit constrained column widths.
  - Vertical border continuity across multiline sub-rows.
- **Test Suites**:
  - `tests/unit/text_test.nox`
  - `tests/unit/core_color_wrap_test.nox`
  - `tests/unit/table_multiline_test.nox`

---

## [0.1.0] - 2026-10-26

### Added
- **Core Module (`rune.core`)**:
  - `Style` and ANSI color management supporting 16 foreground and background colors.
  - SGR code generator with automatic reset codes to prevent style leakage.
  - `strip_ansi` and `sanitize_ansi` for stripping malicious escape codes and measuring visible cell length.
  - `Console` and `ConsoleOptions` supporting stdout and capture sinks for testing.
  - Environment-aware capability detection (`NO_COLOR`, `CLICOLOR_FORCE`, `TERM=dumb`, `CI`).
- **Render Module (`rune.render`)**:
  - `Rule`: horizontal dividers with custom characters, alignments, and titles.
  - `Panel`: customizable box borders (`rounded`, `square`, `double`, `ascii`) with title and padding.
  - `Table`: tabular layout with auto-width calculation, alignments (left, center, right), and borders.
  - `Tree`: hierarchical branching tree visualization with iterative stack execution.
- **Progress Module (`rune.progress`)**:
  - `Task` tracking completion, percentages, and status.
  - `ProgressBar` rendering with unicode block characters and ASCII fallback.
  - `Spinner` with unicode dots animation and non-TTY plain text status fallback.
- **Prompt Module (`rune.prompt`)**:
  - `prompt_text` with default fallback and non-interactive protection.
  - `confirm` for yes/no boolean input.
  - `select_choice` for numbered or keyword selection.
  - Explicit `PromptError` raised when password masking is attempted without runtime echo suppression.
- **CLI Framework (`rune.cli`)**:
  - Declarative `Argument` and `Option` specifications.
  - Subcommand tree routing (`Command.add_subcommand`).
  - Typed conversions for `str`, `int`, `float`, and `bool` flags.
  - Automatic rich `--help` generation and standard exit codes (0 for success, 2 for usage errors).
- **Test Suite**:
  - Unit tests covering core, rendering, progress, prompts, and CLI parsing.
  - End-to-end integration tests verifying cross-module interoperability.
