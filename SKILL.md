---
name: coding-conventions
description: Enforce PHP coding standards including tab indentation, K&R braces, single concrete type hints (no mixed or complex union types), untyped class properties, spacing inside parentheses and brackets, aligned variable assignments, Yoda comparisons, and minimal comments. Use whenever writing, editing, refactoring, or formatting PHP code.
---

# PHP Coding Conventions (PHP 8.0+)

Apply when writing, editing, refactoring, formatting, or reviewing PHP.

## 1. Files and imports

- Tabs, LF, no closing `?>`.
- `<?php` on line 1, `namespace` on line 2; one blank line after `namespace` and after the `use` block; one `use` per line.
- Import global classes via `use` (`use RuntimeException;`), never inline `\Foo`. No unused imports.
- File name = PascalCase class name. No redundant prefixes in sub-namespaces (`App\Tools\Base`, `App\Tools\Exception`, not `ToolInterface`/`ToolException`).

## 2. Types

- Every parameter and return has a single concrete type (`string`, `int`, `bool`, `array`, `?int`). No `mixed`, no unions.
- Properties are untyped: `private $data;`, never `private array $data;`.
- No `declare( strict_types=1 );` unless the project requires it.

## 3. Visibility

- `public` only for real entrypoints/API (`run()`, `execute()`, `get_name()`).
- `protected` only when subclasses actually use or override it.
- Everything else `private`.

## 4. Thin orchestrator

`Loader` only wires dependencies and dispatches flow. Each concern (HTTP auth, JsonRPC, Registry, SchemaOrgClient…) lives in its own class — no business/protocol logic in `Loader`.

## 5. Braces and spacing

- K&R: `{` on the same line. Empty methods on one line: `public function unlink( array $link ) {}`.
- Spaces inside parentheses and non-empty brackets: `get_option( 'x' )`, `[ 'a', 'b' ]`; empty: `[]`.
- Space after casts and `!`: `(int) $timeout`, `! empty( $data )`.
- Keys: `$data['id']` for literals, `$schema[ $key ]` for variables.
- No spaces around `->`, `::`, `??`, `?:`, `++`.
- `new Registry;` without args, `new GetSchemaFields( $client );` with args.

## 6. Conditions

- Yoda + strict: `'POST' === $method`, `null === $tool`, `in_array( $x, $list, true )`.
- Early returns over nesting.
- Use ternary as much as possible: whenever a value or `return` depends on a two-branch condition, write it as one ternary instead of `if`/`else`: `return empty( $keys ) ? [] : array_values( $keys );`. Keep it on one line unless it's really too long. Prefer the shorter forms when they fit: `$a ?? $b` (null), `$a ?: $b` (falsy).
- Keep conditions on one line if readable. Otherwise: one clause per line, indented one tab, `&&`/`||` leading, `) {` on its own line.
- One blank line before a control structure and after its closing `}` (including inside loops):

```php
foreach ( $items as $item ) {
	if ( $condition ) {
		continue;
	}

	$processed[] = $item;
}
```

## 7. Arrays and alignment

- Short syntax `[]` only. Multi-line arrays: aligned `=>`, trailing comma.
- Consecutive assignments form one block with aligned `=`; no blank lines inside it, one blank line before the next control structure or `return`.

```php
$type_info = $this->get_schema_type( $type_name );
$schema    = $this->normalize( $type_name, $data );
$payload   = [
	'jsonrpc' => '2.0',
	'id'      => $id,
];
```

## 8. Naming

Classes `PascalCase`; methods, functions, properties, variables `snake_case`; constants `UPPER_SNAKE_CASE`.

## 9. Comments

- Keep comments minimal. Don't add a comment or docblock that repeats what the name, signature or code already says.
- Comment only when it's really needed: a non-obvious reason, a workaround, a gotcha, or a format quirk.
- Core/shared files (helpers, utilities) stay generic: no comments naming a specific integration, builder or plugin. Describe the data format instead (e.g. "`"` is a JSON-encoded quote"). Integration-specific notes (e.g. "Divi 5 stores quotes as `"`") go in that integration's own file.

## Gotchas

- Empty JSON object: `json_encode( (object) [] )` → `{}`.
- Run `php -l <file>` after every PHP edit.
