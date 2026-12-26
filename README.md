# spacemit-data

The registers of SpacemiT's K1 and K3 chips as data, and `spacemit-pac`, the Rust crate
generated from it. The crate is `no_std` and has no dependencies.
[spacemit-rs](https://github.com/kyanitecomputer/spacemit-rs) is built on it.

> **Not tested on hardware.** The data comes from SpacemiT's public manuals and source code.
> Where those contradict each other, `provenance/` says which one we followed and why.

## Use the crate

Pick the core your program runs on:

```toml
[dependencies]
spacemit-pac = { git = "https://github.com/kyanitecomputer/spacemit-data", features = ["k3-rcpu1"] }
```

| Feature | Core |
|---|---|
| `k1-rcpu` | K1, N308 (RV32) |
| `k3-rcpu0`, `k3-rcpu1` | K3, RT24 (RV64), first and second core |

An address in the crate is a fact from a manual. It doesn't mean that your core can reach it,
or that Linux isn't using the device. [docs/reference.md](docs/reference.md) lists the modules
and the registers that need special care.

## Change a register

| Path | Holds |
|---|---|
| `data/registers/`, `data/chips/` | The registers, and which core sees which. **Edit these** |
| `spacemit-pac/` | Generated. Never edit `src/` by hand |
| `spacemit-data-gen/` | The generator, on top of [our chiptool fork](https://github.com/kyanitecomputer/chiptool) |
| `provenance/` | The source of each fact, and [what is covered](provenance/COVERAGE.md) |

```sh
cargo run --locked --manifest-path spacemit-data-gen/Cargo.toml   # generate
scripts/check.sh                                                  # everything there is to check
```

Commit the data, its source in `provenance/` and the generated code together.

## Contributing

The [contributing guide](https://github.com/kyanitecomputer/.github/blob/main/CONTRIBUTING.md) applies to all Kyanite repositories.
Working with an LLM? [AGENTS.md](AGENTS.md) is written for it, and
[Using LLMs](https://github.com/kyanitecomputer/.github/blob/main/CONTRIBUTING.md#using-llms) has the
rules. Please report vulnerabilities [in private](https://github.com/kyanitecomputer/.github/blob/main/SECURITY.md).

## License

[Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your option.
