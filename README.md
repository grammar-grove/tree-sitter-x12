# tree-sitter-x12

[![CI](https://github.com/grammar-grove/tree-sitter-x12/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-x12/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for EDI X12, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [hugginsio/tree-sitter-x12](https://github.com/hugginsio/tree-sitter-x12) and detached from its fork network.
Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced
commit.

"X12" is a trademark of X12 Incorporated. This grammar is not endorsed by, sponsored by, or affiliated with X12
Incorporated or ASC X12.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

The grammar splits a document into segments and elements for highlighting; it does not validate content or structure.

- The delimiters are fixed: `*` between elements and `~` after a segment. Delimiters declared differently in the ISA
  header, a newline terminator included, are not read.
- `>` is a `component_element_separator` only when it is the whole last element of a segment (ISA16); an element that is
  just `>` anywhere else is a parse error.
- Composite and repeated elements are not split: `HC>99213` is one `alphanumeric` node.
- Binary segments (`BIN`, `BDS`) whose data holds `*` or `~` are split at those characters.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE) for the changes made in Grammar Grove. The upstream grammar is under
[BSD-3-Clause](LICENSE-BSD-3-Clause).
