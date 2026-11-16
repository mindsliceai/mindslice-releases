<p align="left"><img src="./mindslice-logo.png" alt="Mindslice" width="90"></p>

# Mindslice

**Give your AI coding agents the context they need, across projects.**

Mindslice helps you organize knowledge as local Markdown and make the relevant
parts available to the projects and coding agents that need them. Keep useful
context close to your code without copying it from one repository to another.

The Mindslice CLI lets you connect projects to knowledge bases, search and read
selected knowledge, and set up optional agent guidance. It also includes a
local browser-based knowledge reader.

Mindslice is currently an early, local-first release.

## Get started

Once the first formula has been published, install on macOS or Linux with
Homebrew:

```sh
brew install mindsliceai/tap/mindslice
```

Or download the archive for your platform from
[Releases](https://github.com/mindsliceai/mindslice-releases/releases), extract
it, and put the `mindslice` executable (`mindslice.exe` on Windows) on your
`PATH`. Git is required.

Start the local service, connect a knowledge base, and initialize your project:

```sh
mindslice service start
mindslice connect
mindslice init .
```

Run `mindslice --help` to explore the available commands. For future Homebrew
upgrades, run `brew upgrade mindslice`.
