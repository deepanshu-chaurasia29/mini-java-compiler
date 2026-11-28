# Changelog

All important changes of this project are written here.

## [1.0.0] - 2026-11-28

### Added
- Lexer with line and column positions, comments and clear lexical errors
- Recursive-descent parser and AST (declarations, assignment, print, expressions, precedence)
- Semantic analyzer with a symbol table (undeclared variables, duplicate declarations)
- Code generator for a stack-based instruction set
- MiniVM with stack underflow and division by zero detection
- Command line options `--tokens`, `--ast` and `--show-code`
- 133 unit and end-to-end tests