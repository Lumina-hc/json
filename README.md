# json

JSON toolkit for [LuminaLang](https://github.com/Lumina-hc/LuminaLang): validate and
query JSON text by path, inspect objects and arrays, build JSON, and format it.
It is a drop-in superset of the standard library's `json` module, so installing
it adds the extra helpers without changing existing `use json::...` code.

## Install

```bash
pho add json
```

## Usage

```lum
use io::println
use json::valid, get_str, get_int, get_bool, array_strings, pretty

fn main() i32 {
    let cfg: string = "{\"name\":\"demo\",\"server\":{\"port\":8080,\"tls\":true},\"tags\":[\"web\",\"cli\"]}"
    if not valid(cfg) {
        println("bad config")
        back 1
    }
    println(get_str(cfg, "name"))
    println(get_int(cfg, "/server/port"))
    println(get_bool(cfg, "server.tls"))
    let tags: []string = array_strings(cfg, "tags")
    for t in tags {
        println(t)
    }
    println(pretty("{\"a\":[1,2],\"b\":{}}"))
    back 0
}
```

## Paths

Two forms are accepted by every path-taking function:

- Dotted path: `server.port`, `tags.1`, `items.0.id`.
- JSON Pointer (RFC 6901): `/server/port`, `/tags/1`, `/a~1b/~0key`. Use this
  when a key contains `.` or `/`; `~1` decodes to `/` and `~0` to `~`.
- `""` is the root value.

Missing paths return `""` / `0` / `false`. Invalid JSON is treated as missing.

## API

### Validation and low-level helpers

| Function | Result | Notes |
| -------- | ------ | ----- |
| `valid(s) bool` | whether `s` is one valid JSON value | trailing garbage is rejected |
| `kind(s) i32` | 0 invalid, 1 number, 2 string, 3 array, 4 object, 5 true, 6 false, 7 null | same codes as the stdlib |
| `escape(s)`, `unescape(s)`, `quote(s)` | JSON string escaping / unescaping / quoting | |
| `parse_int(s) i32`, `parse_f64(s) f64`, `parse_bool(s) i32` | parse a JSON token at the start of `s` | `parse_bool` returns -1 when not a bool |
| `num(v)`, `numf(v)`, `boolean(v)` | serialize scalars | |
| `array_int`, `array_f64`, `array_bool`, `array_string` | serialize typed slices | |
| `array_raw(a []string)` | join already-encoded JSON values into an array | |
| `object(m map)` | JSON object with string values, sorted keys | |
| `object_raw(m map)` | JSON object with raw JSON values, sorted keys | |

### Reading values

| Function | Result | Notes |
| -------- | ------ | ----- |
| `get(s, p) string` | raw JSON text of the value at `p` | `""` when missing |
| `get_str(s, p) string` | unescaped string value | numbers/booleans come back as their raw text; `null` gives `""` |
| `get_str_or(s, p, def) string` | string value or `def` | also falls back for `null` |
| `get_int(s, p) i32` | integer value | missing/`null` gives `0` |
| `get_int_or(s, p, def) i32` | integer value or `def` | |
| `get_f64(s, p) f64` | floating-point value | |
| `get_bool(s, p) bool` | boolean value | |
| `has(s, p) bool` | whether the path exists | an existing `null` counts as present |
| `kind_at(s, p) i32` | kind code of the value at `p` | 0 when missing |
| `type_of(s, p) string` | `"number"`, `"string"`, `"array"`, `"object"`, `"boolean"`, `"null"` or `"missing"` | |

### Inspecting structures

| Function | Result | Notes |
| -------- | ------ | ----- |
| `array_len(s, p) i32` | element count | 0 for non-arrays |
| `object_len(s, p) i32` | member count | 0 for non-objects |
| `keys(s, p) []string` | object keys in source order, unescaped | empty for non-objects |
| `elements(s, p) []string` | raw JSON text of each array element | empty for non-arrays |
| `members(s, p) map` | object key to raw JSON value | handy with `object_raw` |
| `array_strings(s, p) []string` | decoded string elements | non-strings keep raw text |
| `array_ints(s, p) []i32` | integer elements | non-numbers parse as 0 |
| `array_f64s(s, p) []f64` | floating-point elements | |
| `array_bools(s, p) []bool` | boolean elements | |

### Formatting

| Function | Result | Notes |
| -------- | ------ | ----- |
| `pretty(s) string` | indented with two spaces, spaces after `:` | strings are preserved verbatim |
| `compact(s) string` | minified, whitespace outside strings removed | |

## License

Apache-2.0