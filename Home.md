BlockSuite is a framework providing building blocks for collaborative applications. With BlockSuite, you can build complex applications with fine-grained collaborative features without going down the rabbit hole of rich text editors and conflict resolution algorithms.

> ⚠️ This project is under heavy development and is in a stage of rapid evolution. Stay tuned!

## Resources

* 🚧 [Introduction](https://github.com/toeverything/blocksuite#introduction)
* 🚧 Tutorial
* 🚧 Examples
  * [Latest Playground](https://block-suite.pages.dev/?init)
  * [AFFiNE Alpha Editor](https://pathfinder.affine.pro/)
* 🚧 API Reference
* 🚧 Troubleshooting
* 🚧 [Releases](https://github.com/toeverything/blocksuite/releases)

## Help & Community

* [GitHub Discussions](https://github.com/toeverything/blocksuite/discussions)
* [Slack Channel](https://join.slack.com/t/blocksuitedev/shared_invite/zt-1h0zz3b8z-nFpWSu6a6~yId7PxiMcBHA)
* [AFFiNE Community](https://community.affine.pro/c/open-development/)
* [Twitter](https://twitter.com/BlockSuiteDev)

## Current Status

The BlockSuite team now focuses on developing first-party blocks built for AFFiNE. Its developer documentation is not yet complete. But the project structure in this repository should already demonstrate some critical points about how it's supposed to be reused as a progressive framework:

- The `packages/store` package is a data store built for general-purpose state management.
- The `packages/blocks` package holds the default BlockSuite editable blocks.
- The `packages/editor` package ships a complete BlockSuite-based editor.
