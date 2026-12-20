# arrays

Array utilities for [NEXA](https://github.com/NEXA-New-Language/nexa):
sort, reverse, contains / index_of / count_of, unique, copy, slice,
first / last, and element-wise equality.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
nexa add arrays
```

```nexa
import arrays

print(arr_sorted([3, 1, 2])[0])        // 1
print(arr_contains([10, 20], 20))      // true
print(arr_index_of_string(["a", "b"], "b"))  // 1
```

`import arrays` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

The unsuffixed name works on `[Int]`; `_float` on `[Float]`, `_string`
on `[String]`. Array overloads under one name do not resolve in NEXA
today, so each element type gets its own name (same convention as the
math package). For example the String index search is
`arr_index_of_string(["a", "b"], "b")`, which is `1`.

| Action | Notes |
| --- | --- |
| `arr_sorted(xs)` / `arr_sorted_float(xs)` | New array, ascending, insertion sort O(n^2); input unchanged |
| `arr_reverse(xs)` (+`_float`/`_string`) | New array, reversed |
| `arr_contains(xs, v)` (+variants) | `Bool` |
| `arr_index_of(xs, v)` (+variants) | First index, or `-1` |
| `arr_count_of(xs, v)` (+variants) | Occurrence count |
| `arr_unique(xs)` (+variants) | Duplicates removed, first-occurrence order, O(n^2) |
| `arr_copy(xs)` (+variants) | Independent copy (plain assignment aliases) |
| `arr_slice(xs, start, end)` (+variants) | End exclusive; bounds clamped |
| `arr_first(xs)` / `arr_last(xs)` (+variants) | Non-empty only |
| `arr_equal(a, b)` (+variants) | Same length and elements in order |
| `arr_self_check()` | Smoke test, returns `true` |

Sum / min / max / average live in the `math` package and are not
duplicated here.

## Failure behavior and honest limits

- **No String sort.** NEXA has no string ordering comparison (only
  `==`), so `arr_sorted_string` cannot exist yet.
- **Float equality is exact.** `arr_contains_float` etc. compare with
  `==`; computed Floats that differ by rounding will not match.
- **`arr_first` / `arr_last` of an empty array abort** (failed assert)
  instead of returning a made-up value.
- **O(n^2) sort and unique.** Fine for UI-sized arrays; not a
  large-data library.

## Development

```sh
nexa check   # type/syntax check of the library itself
nexa test    # assert-based tests in tests/test_arrays.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
