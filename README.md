<p align="center"><img src="docs/assets/banner.png" alt="yoga-wasm: Planned Python binding for the Yoga layout engine, with only a stub so far" width="880"></p>

<p align="center"><strong>Planned Python binding for the Yoga layout engine, with only a stub so far</strong></p>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/python-yoga-wasm" alt="License"></a> <a href="https://github.com/conao3/python-yoga-wasm/stargazers"><img src="https://img.shields.io/github/stars/conao3/python-yoga-wasm?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#installation">Installation</a> | <a href="#development">Development</a> | <a href="#license">License</a></p>

<h1>yoga-wasm</h1>

Python bindings for [Yoga](https://yogalayout.dev/), Facebook's cross-platform layout engine, via WebAssembly.

## Overview

yoga-wasm provides a Python interface to the Yoga layout engine by running the WebAssembly build using [wasmtime](https://wasmtime.dev/). Yoga implements Flexbox-style layout algorithms and is used in production by React Native, Litho, and other frameworks.

## Requirements

- Python 3.11 or later

## Installation

```bash
pip install yoga-wasm
```

## Development

### Prerequisites

- [Poetry](https://python-poetry.org/) for Python dependency management
- [Node.js](https://nodejs.org/) and [pnpm](https://pnpm.io/) for fetching the WASM binary

### Setup

Clone the repository and install dependencies:

```bash
git clone https://github.com/conao3/python-yoga-wasm.git
cd python-yoga-wasm

# Fetch the Yoga WASM binary
make init

# Install Python dependencies
poetry install
```

### Running

```bash
poetry run yoga-wasm
```

## License

Apache-2.0
