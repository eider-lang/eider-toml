# eider-toml: reference

The [README](../README.md) has the introduction and complete examples.

- **Typed values** (`import toml`, eider-lang #167): a type with `@[derive(Serialize, Deserialize)]`
  goes to TOML with `toml.to_string(x)` and comes back with
  `let r: Result[Config, serialization.Error] = toml.from_string(text)`. `@[serialization(...)]` shapes the
  mapping for every format and `@[toml(...)]` (`name`, `skip`, `default`, `rename_all`, `tag`,
  `unknown`) for this one. Records are tables, lists of records `[[arrays of tables]]`, an absent
  option is left out, bytes are base64 text, a `time.DateTime` is a TOML date-time. Errors name
  their place (`servers[1].port`).
- **The document** (`import toml.doc`): `doc.parse(bytes)` reads all of TOML 1.0 into a tree
  (any depth of arrays and tables, dotted keys, every string form, floats, date-times) and checks
  the spec's rules for redefinition. Every node keeps its source line (`doc.line`); `doc.get`,
  `doc.len`, `doc.key_at` and `doc.child_at` walk the tree, and nodes are numbered in the order
  of the file.
- **Typed values with lines**: `toml.from_doc(d)` reads a typed value from a parsed document
  (`toml.from_node(d, node)` from one of its nodes), so the document is still there to ask where
  things are. `doc.locate(d, path)` is the node a path names and `doc.line_at(d, path)` its
  line, for an error of the read (`doc.line_at(d, e.path)`) or for a value the program then
  finds fault with:

  ```eider
  let d = doc.parse(src)?                      // Err: line, column, message
  let r: Result[Config, serialization.Error] = toml.from_doc(d)
  match r {
      Ok(c) => ...                             // doc.line_at(d, "server.port".bytes()): where a value is
      Err(e) => ...                            // doc.line_at(d, e.path): the line of what is wrong
  }
  ```
- **The flattened subset** (older): `toml.parse(bytes)` flattens a document of a subset of TOML
  into `Entry` values keyed by their full dotted key (the n-th `[[a]]` table is the prefix
  `a.<n>`), with source lines; `get`, `children` and `quote` work on that. eider-lang's tools
  read their files through the document now (eider-lang #174); the subset stays for the programs
  that use it, and new code should read typed values or the document.

Errors of the parser carry the line and column.

Used by: eider-lang (eider-pkg).
