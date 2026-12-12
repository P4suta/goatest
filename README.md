# Goatest

Goatest maintenance has ended, and its successor mjul is in development at https://github.com/P4suta/mjul.

## Installation

```sh
git clone https://github.com/P4suta/goatest.git
cd goatest
mise install go
mise x -- go install ./cmd/goatest
```

## Usage

```sh
mise x -- go mod download all
goatest init
goatest plan ./...
```

## Documentation

[Read the documentation](docs/README.md).

## License

Licensed under the [Apache License, Version 2.0](LICENSE-APACHE) or the [Massachusetts Institute of Technology (MIT) license](LICENSE-MIT), at your option.
