The Mk48 project is divided into several parts:
***
The [assets](https://github.com/SoftbearStudios/mk48/tree/main/assets) which are modeled and rendered in [Blender](https://www.blender.org).
* All models were created by [@finnbear](https://github.com/finnbear). Ask him if you have questions.
***
The [client](https://github.com/SoftbearStudios/mk48/tree/main/client) which is written in [Svelte](https://github.com/sveltejs/svelte) and [Rust](https://www.rust-lang.org/) compiled to [WebAssembly](https://webassembly.org/).
* Follow the same style of formatting currently present (and run `cargo fmt`).
* Most of it was created by [@finnbear](https://github.com/finnbear). Ask him if you have questions.
***
The [server](https://github.com/SoftbearStudios/mk48/tree/main/server) is written in [Rust](https://www.rust-lang.org/).
* Follow the same style of formatting currently present (and run `cargo fmt`).
* All code files must start with the copyright header:
> // SPDX-FileCopyrightText: 2021 Softbear, Inc.  
> // SPDX-License-Identifier: AGPL-3.0-or-later
* We generally use `f32` for math.
* In general if the focus of a change is to increase performance, its beneficial to write benchmarks to backup your claim.
