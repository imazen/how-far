# <img src="https://raw.githubusercontent.com/imazen/how-far/main/assets/icon.svg" width="32" height="32" align="absmiddle" alt=""> how-far

<!-- crates.io:skip-start -->
[![CI](https://img.shields.io/github/actions/workflow/status/imazen/how-far/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/imazen/how-far/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/how-far?style=flat-square)](https://crates.io/crates/how-far)
[![docs.rs](https://img.shields.io/docsrs/how-far/latest?style=flat-square)](https://docs.rs/how-far/latest/how_far/)
[![deps.rs](https://deps.rs/crate/how-far/latest/status.svg?style=flat-square)](https://deps.rs/crate/how-far)
[![MSRV](https://img.shields.io/badge/MSRV-1.88-52525b?style=flat-square)](https://github.com/imazen/how-far/blob/main/Cargo.toml)
[![crates.io downloads](https://img.shields.io/crates/d/how-far?style=flat-square)](https://crates.io/crates/how-far)
<!-- crates.io:skip-end -->

<a href="#license--support">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.imazen.io/badges/how-far-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://www.imazen.io/badges/how-far-light.svg">
    <img alt="Imazen-Supported how-far spec plate" src="https://www.imazen.io/badges/how-far.svg">
  </picture>
</a>

[Documentation and interactive examples](https://imazen.github.io/how-far/) · [API reference](https://docs.rs/how-far)

Add cooperative cancellation and progress to a Rust library through one
argument: `&dyn Pulse`. Your functions keep their ordinary inputs and results.
The caller chooses whether to track progress, display it, or collect diagnostics.

## Start with one function

This library function reports completed bytes and checks for cancellation.
It needs only `how-far`; the application adds `how-far-along` to observe it.

```rust
use how_far::{prelude::*, StopReason};
use how_far_along::{Phase, PulseTree, Total, Unstoppable};

fn checksum(bytes: &[u8], pulse: &dyn Pulse) -> Result<u64, StopReason> {
    pulse.check()?;
    let mut sum = 0;
    for &byte in bytes {
        sum += u64::from(byte);
        pulse.step(1)?; // Count completed work, then check for cancellation.
    }
    Ok(sum)
}

let bytes = b"hello";
let tree = PulseTree::new(
    Phase::new("checksum", Total::Exact(bytes.len() as u64)), Unstoppable);
let observer = tree.observer();
let sum = checksum(bytes, &tree).finish_phase(tree)?;
assert_eq!(sum, 532);
assert_eq!(observer.snapshot().fraction(), Some(1.0));
# Ok::<(), StopReason>(())
```

The library reports work; the caller finishes the root with its result.
`.finish_phase(tree)` records success, failure or cancellation and returns that
same result. Keep it before `?` so errors also reach the tracker. The observer
can be retained by a UI or another thread while work runs.

Pass `&how_far::NoPulse` when you need neither tracking nor cancellation, or
`&how_far::StopOnly::borrowed(&token)` for cancellation alone. A `Pulse` is also
an [`enough::Stop`](https://github.com/imazen/enough), so existing stop-aware
code can use the same handle. For tight loops, `pulse.paced(64)` batches reports
and checks; finish with `pace.finish()` to check the last partial batch.

## Add it to your project

Use the 0.1 release:

```toml
[dependencies]
how-far = "0.1.0"
how-far-along = "0.1.0"
```

For a library, keep only `how-far` in production dependencies; put the tracker
in `dev-dependencies` when it is used only by tests and examples. All three
crates need Rust 1.88. Core is `no_std + alloc`, has no feature flags, and depends
only on `enough`. [Dependency details](docs/how-far-integration.md#dependencies)
cover diagnostics and matching an existing `enough` dependency.

## Grow with the work

Start with checkpoints. Add structure when you have distinct operations to show:

| Your work | Pattern |
| --- | --- |
| Different sequential operations | Bind variables with `Stages::define`, then `stages.begin(decode)` and ordinary function calls. [Example](crates/how-far/README.md#several-operations) |
| Independent branches that join | `stage.fork([specs...])` gives each branch a handle; your threads or async runtime schedule and join them. [Example](docs/how-far-integration.md#forkjoin-with-different-operations) |
| The same operation over a runtime-sized list | `Stages::new` and `begin_next()` inside the loop. [Example](examples/how-far-pipeline/src/lib.rs) |

Each active handle uses the same `.finish_phase(handle)?` result handoff.
Stages need no closures; `run` and `complete_with` remain optional conveniences.
[The integration guide](docs/how-far-integration.md) explains custom errors,
optional stages, cancellation and caller-owned completion.

| Crate | Use it for |
| --- | --- |
| [`how-far`](crates/how-far/README.md) | Library-facing cancellation, counters, weighted stages and result handoffs. `no_std + alloc`. |
| [`how-far-along`](crates/how-far-along/README.md) | Application progress trees, snapshots, callbacks and optional display smoothing. `no_std + alloc`; `std` is the default. |
| [`how-far-really`](crates/how-far-really/README.md) | Tests and tuning: find missing handoffs, checkpoint gaps and uneven progress. Requires `std`. |

Try the [cross-crate example](examples/how-far-app/README.md) from this checkout:

```sh
cargo run -p how-far-example-app --example integration
```

The quickstart and integration guide run as doctests. See
[design and API boundaries](docs/how-far-design.md),
[testing and tuning](docs/how-far-testing-and-tuning.md),
[validation coverage](docs/how-far-validation.md), and
[compile-cost measurements](benchmarks/stage-reservations-2026-10-12.md).

## License & Support
**Imazen-Supported:** Tier 1 — Core Production · **API (Semver):** Evolving

Sustainably maintained by [Imazen](https://www.imazen.io). Our business, for the last 15 years, has been entirely focused on providing reliable OSS libraries, tools, and imaging servers to developers. Need our dual-licensed `zen*` codecs or imaging servers in closed-source or SaaS projects? One [All Products Pack](https://www.imazen.io/pricing) commercial-permissive license covers all of them (starting at $1 for qualifying startups/OSS).

Licensed under either of [MIT](https://github.com/imazen/how-far/blob/main/LICENSE-MIT) or [Apache-2.0](https://github.com/imazen/how-far/blob/main/LICENSE-APACHE),
at your option.

## Part of the Imazen Ecosystem

| | |
|:--|:--|
| **Codecs** ¹ | [zenjpeg] · [zenpng] · [zenwebp] · [zengif] · [zenavif] · [zenjxl] · [zenjxl-decoder] · [jxl-encoder] · [zenbitmaps] · [zentiff] · [ultrahdr] |
| Internals & compression | [rav1d-safe] · [zenavif-parse] · [zenavif-serialize] · [zenav1-svt] · [zenflate] · [zenzstd] · [zenhash] |
| Processing & color | [zenresize] · [zenquant] · [zenblend] · [zenfilters] · [zensally] · [zentone] · [zenpixels] · [zenpixels-convert] · [linear-srgb] · [garb] · [zenyuv] · [lcms] |
| Pipeline, metrics & ML | [zenpipe] · [zencodec] · [zencodecs] · [zenlayout] · [zennode] · [zenwasm] · [zensim] · [zensim-regress] · [fast-ssim2] · [butteraugli] · [zenanalyze] · [zenpredict] · [zenpicker] · [zenanalyze-api] · [imazen-26] |
| Rust foundations | [archmage] · [magetypes] · [magemath] · [enough] · **how-far** · [how-far-really] · [whereat] · [zenbench] · [winarm-cpufeatures] · [cargo-copter] · [cargo-read] |
| Products & catalog | [Imageflow] ([.NET][imageflow-dotnet] · [Node][imageflow-node] · [Go][imageflow-go]) · [Imageflow Server] · [ImageResizer] (C#) · [All 80+ crates & support tiers](https://www.imazen.io/open-source) · [All Products Pack](https://www.imazen.io/pricing) |

<sub>¹ 100% safe, pure-Rust codecs</sub>

[Imazen Open Source](https://www.imazen.io/open-source) · [All Products Pack ($1+)](https://www.imazen.io/pricing) · [@imazen](https://github.com/imazen) · [@lilith](https://github.com/lilith) · [lib.rs/~lilith](https://lib.rs/~lilith)

[zenjpeg]: https://github.com/imazen/zenjpeg
[zenpng]: https://github.com/imazen/zenpng
[zenwebp]: https://github.com/imazen/zenwebp
[zengif]: https://github.com/imazen/zengif
[zenavif]: https://github.com/imazen/zenavif
[zenjxl]: https://github.com/imazen/zenjxl
[zenjxl-decoder]: https://github.com/imazen/zenjxl-decoder
[jxl-encoder]: https://github.com/imazen/jxl-encoder
[zenbitmaps]: https://github.com/imazen/zenbitmaps
[zentiff]: https://github.com/imazen/zenextras
[ultrahdr]: https://github.com/imazen/ultrahdr
[rav1d-safe]: https://github.com/imazen/rav1d-safe
[zenavif-parse]: https://github.com/imazen/zenavif
[zenavif-serialize]: https://github.com/imazen/zenavif
[zenav1-svt]: https://github.com/imazen/zenav1-svt
[zenflate]: https://github.com/imazen/zenflate
[zenzstd]: https://github.com/imazen/zenzstd
[zenhash]: https://github.com/imazen/zenhash
[zenresize]: https://github.com/imazen/zenresize
[zenquant]: https://github.com/imazen/zenquant
[zenblend]: https://github.com/imazen/zenblend
[zenfilters]: https://github.com/imazen/zenpipe
[zensally]: https://github.com/imazen/zensally
[zentone]: https://github.com/imazen/zentone
[zenpixels]: https://github.com/imazen/zenpixels
[zenpixels-convert]: https://github.com/imazen/zenpixels
[linear-srgb]: https://github.com/imazen/linear-srgb
[garb]: https://github.com/imazen/garb
[zenyuv]: https://github.com/imazen/zenjpeg
[lcms]: https://github.com/imazen/lcms
[zenpipe]: https://github.com/imazen/zenpipe
[zencodec]: https://github.com/imazen/zencodec
[zencodecs]: https://github.com/imazen/zenpipe
[zenlayout]: https://github.com/imazen/zenpipe
[zennode]: https://github.com/imazen/zennode
[zenwasm]: https://github.com/imazen/zenwasm
[zensim]: https://github.com/imazen/zensim
[zensim-regress]: https://github.com/imazen/zensim
[fast-ssim2]: https://github.com/imazen/fast-ssim2
[butteraugli]: https://github.com/imazen/butteraugli
[zenanalyze]: https://github.com/imazen/zenanalyze
[zenpredict]: https://github.com/imazen/zenanalyze
[zenpicker]: https://github.com/imazen/zenanalyze
[zenanalyze-api]: https://github.com/imazen/zenanalyze
[imazen-26]: https://github.com/imazen/imazen-26
[archmage]: https://github.com/imazen/archmage
[magetypes]: https://github.com/imazen/archmage
[magemath]: https://github.com/imazen/archmage
[enough]: https://github.com/imazen/enough
[how-far-really]: https://github.com/imazen/how-far
[whereat]: https://github.com/lilith/whereat
[zenbench]: https://github.com/imazen/zenbench
[winarm-cpufeatures]: https://github.com/imazen/winarm-cpufeatures
[cargo-copter]: https://github.com/imazen/cargo-copter
[cargo-read]: https://github.com/imazen/cargo-read
[Imageflow]: https://github.com/imazen/imageflow
[Imageflow Server]: https://github.com/imazen/imageflow-dotnet-server
[ImageResizer]: https://github.com/imazen/resizer
[imageflow-dotnet]: https://github.com/imazen/imageflow-dotnet
[imageflow-node]: https://github.com/imazen/imageflow-node
[imageflow-go]: https://github.com/imazen/imageflow-go
