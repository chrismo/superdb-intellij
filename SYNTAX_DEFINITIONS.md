# SuperSQL Syntax Definitions: Architecture & Sync Strategy

## The Three Syntax Definitions

SuperSQL syntax is defined independently in three places, each serving a different purpose:

| Definition            | Repo             | Format                          | Purpose                                               | Produces                                                  |
|-----------------------|------------------|---------------------------------|-------------------------------------------------------|-----------------------------------------------------------|
| **parser.peg**        | brimdata/super   | Go PEG                          | Actual compilation                                    | Compiler AST                                              |
| **TextMate grammar**  | superdb-lsp      | Regex patterns                  | Tokenization for highlighting (VS Code, GitHub, etc.) | Colored spans                                             |
| **JFlex lexer + BNF** | superdb-intellij | State machine + PEG-like grammar | Full AST for IntelliJ IDE features                    | PSI tree (folding, brace matching, navigation, injection) |

### Source of Truth

All three derive from `brimdata/super/compiler/parser/parser.peg`. They are **siblings**, not a chain:

```
parser.peg (source of truth)
     |
     +----------------+-----------------+
     v                v                 v
TextMate          LSP Server       IntelliJ Native
Grammar                            (JFlex + BNF)
```

## Why Not Derive One From Another?

The JFlex lexer and TextMate grammar look superficially similar (both tokenize), but they serve fundamentally different roles:

- **TextMate grammars** are flat regex patterns. They produce colored spans for display only.
- **JFlex lexers** produce typed tokens that feed into Grammar-Kit's parser, which builds IntelliJ's PSI tree. That tree powers code folding, brace matching, language injection into bash scripts, syntax inspection, and more.

Deriving JFlex from TextMate would mean going from a less expressive format to a more expressive one. Deriving TextMate from JFlex would add unnecessary coupling. Both should derive independently from `parser.peg`.

### PEG-to-JFlex/BNF Requires Judgment

The conversion from `parser.peg` to JFlex + BNF isn't mechanical (see [DECISIONS.md](.claude/DECISIONS.md)):

- **Lexer/parser split**: PEG combines lexing and parsing; Grammar-Kit needs separate JFlex + BNF files
- **Case insensitivity**: Keywords need patterns like `[Ss][Ee][Ll][Ee][Cc][Tt]` in the lexer
- **Error recovery**: `{pin=N}` and `{recoverWhile=...}` attributes are manual additions for IDE resilience
- **Syntax highlighter mapping**: Deciding which color category a token belongs to (keyword vs operator keyword vs type keyword) requires judgment

## How Updates Flow Into This Plugin

The plugin uses a Claude-assisted sync process (the `/sync` slash command):

```
brimdata/super/compiler/parser/parser.peg
         |
         +-> superdb-lsp binary (embeds brimdata/super commit SHA in version string)
         |
         +-> /sync reads that SHA, fetches parser.peg + function .go files
                    |
                    +-> Updates SuperSQL.flex (JFlex lexer)
                    +-> Updates supersql.bnf (Grammar-Kit parser)
                    +-> Updates SuperSQLSyntaxHighlighter.java (token color categories)
                    +-> Updates SuperSQLAnnotator.java (built-in function lists)
                    +-> Regenerates, builds, tests, commits
```

The LSP binary's version string (e.g. `0.51231.0+abc1234`) pins the sync to the **exact** brimdata/super commit the LSP was built against. This guarantees the plugin's native grammar matches the LSP's parser behavior.

## Preventing Drift: Shared Test Corpus

The risk isn't in the definitions themselves -- it's that nobody notices when one falls behind. The practical improvement across repos is a **shared corpus of `.spq` test files** covering all language constructs:

- **Keywords**: all SQL keywords, pipe operators, declaration keywords
- **Types**: all primitive types, PostgreSQL aliases
- **Literals**: strings, numbers, durations, timestamps, IPs, regexes
- **Operators**: all comparison, arithmetic, and special operators
- **Edge cases**: keywords used as identifiers, nested structures, bash interpolation

Each repo validates independently against the corpus:

| Repo             | Validation Method                                        |
|------------------|----------------------------------------------------------|
| brimdata/super   | `super -c` parses the file                               |
| superdb-lsp      | TextMate grammar tokenization tests                      |
| superdb-intellij | Grammar-Kit parser tests + `scripts/validate-test-files.sh` |

This plugin already has `examples/*.spq`, `src/test/testData/parser/`, and a validation script that checks files against the upstream `super` binary. Sharing that corpus with `superdb-lsp` would catch drift at test time rather than by user reports.

## Key Files in This Plugin

| File                                                 | Role                                                  |
|------------------------------------------------------|-------------------------------------------------------|
| `src/main/java/org/clabs/superdb/SuperSQL.flex`      | JFlex lexer (tokenization rules)                      |
| `src/main/java/org/clabs/superdb/supersql.bnf`       | Grammar-Kit BNF (parser rules, ~835 lines)            |
| `SuperSQLSyntaxHighlighter.java`                     | Token-to-color category mapping                       |
| `SuperSQLAnnotator.java`                             | Built-in function recognition (78 scalar, 6 aggregate) |
| `.claude/commands/sync.md`                           | Full sync automation procedure                        |
| `.claude/DECISIONS.md`                               | Architecture decision log                             |
| `EDITOR_TOOLING_SPEC.md`                             | Cross-repo tooling architecture                       |

## References

- [Parser PEG Grammar](https://github.com/brimdata/super/blob/main/compiler/parser/parser.peg) -- source of truth
- [superdb-lsp](https://github.com/chrismo/superdb-lsp) -- TextMate grammar + LSP server
- [Grammar-Kit](https://github.com/JetBrains/Grammar-Kit) -- IntelliJ parser generator
- [LSP4IJ](https://github.com/redhat-developer/lsp4ij) -- IntelliJ LSP integration
