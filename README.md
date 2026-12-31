# gocowsay

A simple Go implementation of `cowsay` that reads piped text from standard input and displays it in a speech balloon spoken by an ASCII figure.

## Prerequisites

- Go 1.26+

## Usage

Run directly with `go run`:

```sh
echo "Hello, Go!" | go run .
```

Or build the binary first:

```sh
go build -o gocowsay
echo "Hello, Go!" | ./gocowsay
```

### Options

| Flag | Default | Description |
| --- | --- | --- |
| `-f` | `cow` | Figure to display (`cow` or `stegosaurus`) |

Example with `stegosaurus`:

```sh
echo "Rawr!" | ./gocowsay -f stegosaurus
```

Or pipe from another command:

```sh
fortune | ./gocowsay
```

## Credits

Inspired by [Flavio Copes' Go Cowsay tutorial](https://flaviocopes.com/go-tutorial-cowsay/).
