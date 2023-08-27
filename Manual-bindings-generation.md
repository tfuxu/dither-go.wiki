## How to manually generate bindings:

#### Prerequisites:

The following packages are required to properly compile bindings:

- Go (>= 1.15.0) `go`
- Python 3 `python`

#### Build instructions:

(Optional) Setup venv:
```sh
python -m venv venv
```

Install Goimports, Gopy and Python requirements:

```sh
go install golang.org/x/tools/cmd/goimports@latest
go install github.com/go-python/gopy@latest
pip install -r requirements.txt
```

Compile bindings using `gopy build`:

```sh
gopy build -no-make -output=dither_go/bindings -vm=python3 ./dither_go github.com/tfuxu/dither-gopy
```