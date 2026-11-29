# Other platforms

To be contributed. The workbench was built and tested on Windows only ([`../4-windows/`](../4-windows/)); none of this work has been done on Linux or macOS.

The architecture pages ([`../2-architecture/`](../2-architecture/)) are written OS-neutral, so the design should carry over; how each piece is done, and which traps lie on the way, will differ. If you build it on another platform and want to share what you found, a contribution is welcome (an issue or a pull request): a page in the shape of [`../4-windows/`](../4-windows/), saying how each architecture piece is done there, what the checks of [`../2-architecture/verification.md`](../2-architecture/verification.md) showed, and the gotchas as symptom, cause and fix.

Until then, an agent building on another platform maps the architecture itself, records each mapping as its own decision, and proves it with the checks rather than assuming that Windows' behaviour carries over.
