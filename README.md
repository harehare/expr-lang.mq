<h1 align="center">expr-lang.mq</h1>

A small, side-effect free expression language ([CEL](https://cel.dev/) subset) implemented as an [mq](https://github.com/harehare/mq) module, for evaluating configuration and policy conditions from untrusted input.

Expressions cannot define functions, loop unboundedly, or access anything outside the environment you pass in. Regular expressions use mq's linear-time engine, and source length, token count and bracket nesting are capped.

## Features

- Literals: numbers, strings (`'..'` / `".."` with escapes), `true`, `false`, `null`, lists, maps
- Operators: `||`, `&&`, `!`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `+`, `-`, `*`, `/`, `%`, `?:`
- `&&` / `||` absorb errors like CEL (`false && missing` is `false`)
- Field and index access: `user.name`, `user["name"]`, `items[0]`, `has(user.email)`
- Functions and methods: `size`, `contains`, `startsWith`, `endsWith`, `matches`, `lowerAscii`, `upperAscii`, `trim`, `split`, `join`, `int`, `double`, `string`, `type`
- Macros: `list.exists(x, ..)`, `all`, `exists_one`, `map`, `filter` (a map iterates its keys)

Numbers are mq numbers, so `/` is true division and `int(x)` truncates.

## Installation

Copy `expr_lang.mq` to your mq module directory, or reference it with `-L`.

```sh
cp expr_lang.mq ~/.local/mq/config/
```

## Usage

```sh
mq -I null 'include "expr_lang" | expr_test("user.age >= 18 && \"admin\" in user.roles", {"user": {"age": 20, "roles": ["admin"]}})'
```

## API

- `expr_parse(src)`: parses into an AST, raising on syntax errors, unknown functions and wrong argument counts
- `expr_eval(expr, env)`: evaluates source text or an AST against `env` (a map of variables)
- `expr_test(expr, env)`: like `expr_eval` but requires a boolean result

Undeclared variables, missing keys, out-of-range indexes and type mismatches raise errors.

## Testing

```sh
mq-test expr_lang_tests.mq
```

## License

MIT
