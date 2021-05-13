The Mk48 project is divided into several parts:
***
The [assets](https://github.com/SoftbearStudios/mk48/tree/main/assets) which are modeled and rendered in [Blender](https://www.blender.org).
* All models were created by [@finnbear](https://github.com/finnbear). Ask him if you have questions.
***
The [client](https://github.com/SoftbearStudios/mk48/tree/main/client) which is written in [Svelte](https://github.com/sveltejs/svelte) and uses [PIXI.js](https://github.com/pixijs/pixi.js).
* Follow the same style of formatting currently present.
* Most of it was created by [@finnbear](https://github.com/finnbear). Ask him if you have questions.
***
The [server](https://github.com/SoftbearStudios/mk48/tree/main/server) is written in Go.
* We use `gofmt` to format the code.
* All code files must start with the copyright header:
> // SPDX-FileCopyrightText: 2021 Softbear, Inc.  
> // SPDX-License-Identifier: AGPL-3.0-or-later
* We generally use `float32` and the [math32](https://github.com/chewxy/math32) package (except in a few cases with documented reasons).
* [@finnbear](https://github.com/finnbear) created the basic framework and [cloud](https://github.com/SoftbearStudios/mk48/tree/main/server/cloud) sub-package.
* [@caibear](https://github.com/caibear) created the [terrain](https://github.com/SoftbearStudios/mk48/tree/main/server/terrain) and [world](https://github.com/SoftbearStudios/mk48/tree/main/server/world) sub-packages and is focused on the performance of the code.
* We use jsoniter for increased performance while (un)marshaling json. Certain types have custom marshalers for performance or special behavior defined in [jsoniter.go](https://github.com/SoftbearStudios/mk48/blob/main/server/jsoniter.go).
* In general if the focus of a change is to increase performance, its beneficial to write benchmarks to backup your claim.
