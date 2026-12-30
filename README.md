# eider-toml

**TOML 1.0 for [Eider](https://github.com/eider-lang/eider-lang) programs: read a configuration file into your own types, with the line of every mistake.**

[Reference](docs/reference.md) · [Development](docs/development.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. It has had no outside security audit.
> `toml.parse` is an older API that reads only a subset of TOML: new code should read typed values or the document.

- **Your types, no mapping code.** Derive `Serialize` and `Deserialize` on a record and it goes to TOML and back.
- **Errors your users can act on.** An error names its place (`servers[1].port`), and a parsed document gives the line in the file.
- **All of TOML 1.0.** Dotted keys, every string form, floats, date-times, inline tables and arrays of tables, with the rules against
  defining something twice.
- **Strict.** A key that your type does not have is an error unless you allow it, so a misspelled setting is found.
- **No capabilities.** It is pure Eider: it can't open a file or a socket. Your program reads the file and passes the text.

## Get started

You need [Eider](https://github.com/eider-lang/eider-lang#get-started) 0.12. In a project (`eider new app` makes one):

```sh
eider add toml --git https://github.com/eider-lang/eider-toml.git --version 0.12.0
```

The package uses nothing, so it needs no grants in `eider.toml`. Then `import toml` for typed values, and `import toml.doc` for the document.

## Examples

### Read and write a type

```rust
import std.serialization
import std.utf8
import toml

@[derive(Serialize, Deserialize)]
type Server = { host: String, port: u16 }

@[derive(Serialize, Deserialize)]
type Config = { name: String, @[serialization(default)] debug: bool, servers: List[Server] }

fn main() uses io {
    let text = """
        name = "shop"

        [[servers]]
        host = "10.0.0.1"
        port = 8080
        """
    let r: Result[Config, serialization.Error] = toml.from_string(String.from(text))
    match r {
        Ok(config) => {
            print("{config.name}: {config.servers[0].host}, port {config.servers[0].port}")
            print(toml.to_string(config).unwrap())
        }
        Err(e) => print(utf8.lossy(serialization.error_text(e)))
    }
}
```

```text
shop: 10.0.0.1, port 8080
name = "shop"
debug = false

[[servers]]
host = "10.0.0.1"
port = 8080
```

### Say which line is wrong

```rust
import std.serialization
import std.utf8
import toml
import toml.doc

@[derive(Serialize, Deserialize)]
type Server = { host: String, port: u16 }

@[derive(Serialize, Deserialize)]
type Config = { server: Server }

fn check(src: str) uses io {
    match doc.parse(src.bytes()) {
        Ok(d) => {
            let r: Result[Config, serialization.Error] = toml.from_doc(d)
            match r {
                Ok(c) => {
                    let line = doc.line_at(d, "server.port".bytes())
                    print("port {c.server.port} is set on line {line}")
                }
                Err(e) => print("line {doc.line_at(d, e.path)}: {utf8.lossy(serialization.error_text(e))}")
            }
        }
        Err(e) => print(utf8.lossy(doc.error_text(e)))
    }
}

fn main() uses io {
    check("[server]\nhost = \"a\"\nport = 80\n")
    check("[server]\nhost = \"a\"\nport = \"http\"\n")
    check("[server]\nhost = \n")
}
```

```text
port 80 is set on line 3
line 3: server.port: expected an integer, found a string
line 2, column 8: expected a value
```

## What is in the box

| Module | What it does |
|---|---|
| `toml` | Typed values: `from_string`, `from_bytes`, `to_string`, `to_bytes`, and `from_doc` for a parsed document |
| `toml.doc` | The whole document as a tree, with the source line of every node |
| `toml` (`parse`, `get`, `children`, `quote`) | The older flattened subset |

The [reference](docs/reference.md) describes each of them. It is used by eider-lang (eider-pkg).

## Limits

- TOML has no null. An absent option is left out of a table, and one inside a list can't be written (an error).
- The top level must be a table, so a value to write is a record, a map or an enum with fields.
- `doc.parse` has no size limit. The typed functions stop at 8 MiB, and so does `doc.parse_with(src, doc.limits())`.
- The document tree is for reading: there is no function that writes a tree back.

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run the tests
```

[docs/development.md](docs/development.md) says how the scripts choose a toolchain and how versions work.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
