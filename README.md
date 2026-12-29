![Waypoint JavaScript engine · component 10 · 0.5.0 · Script source → Boa execution → Value or error](media/route.svg)

[Waypoint Browser](https://github.com/pramit-maity/waypoint-browser)  ·  [Where this fits](https://github.com/pramit-maity/waypoint-browser/tree/v0.5.0/components/browser-js)  ·  [Source](src/engine.rs)  ·  [Try it](#try-it)

# JavaScript engine

**Evaluate JavaScript and resolve modules.** The console can evaluate a snippet without opening a window. In Waypoint, the browser runtime adds the document and network APIs. The language engine uses Boa for parsing, bytecode execution, garbage collection and standard objects.

## Try it

From this repository’s root, use Rust 1.100.1 with Cargo and the platform build tools. The first build needs registry access.

```sh
cargo run --locked --bin waypoint-js -- --eval "6 * 7"
```

The expression evaluates to 42. Next, run `cargo run --locked --bin waypoint-js -- examples/hello.js` to see the file entry point.

Run the library tests with `cargo test --locked --lib`.

## Why Rust here

Boa exposes a Rust API for embedding the interpreter. Waypoint can use it to supply module resolution, track jobs and convert failures into execution reports at the host boundary.

## Limits in 0.5.0

The standalone console has no browser sandbox. Only run trusted examples. The console alone provides no live page DOM, and an engine test cannot establish compatibility with a complete website.

## Read the code

Start with [`src/engine.rs`](src/engine.rs) and [`src/modules.rs`](src/modules.rs). The [original component guide](COMPONENT.md) preserves earlier examples and verification notes. Its references to bundled executables and previous version numbers describe the earlier distribution. This repository contains source.

**AI-assisted development** · Waypoint used AI assistance for implementation, integration and documentation. This component is the `v0.5.0` snapshot of the matching folder in the browser repository.

[← Desktop shell](https://github.com/pramit-maity/waypoint-shell)  ·  [All twelve components](https://github.com/pramit-maity/waypoint-browser#components)  ·  [Web runtime →](https://github.com/pramit-maity/waypoint-runtime)
