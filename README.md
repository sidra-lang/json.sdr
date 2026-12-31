# json.sdr

Pure-Sidra RFC 8259 JSON parser and serializer (`v0.3.0`), featuring both a high-throughput **8-byte flat-tape `JsonDoc` DOM** (`std.simd` + SWAR + Z3-verified kernels) and the composable [`parsec`](https://github.com/sidra-lang/parsec.sdr) / `std.codec` `Value` pipeline.

## Installation

Add `json` to your `sidra.toml`:

```toml
[deps]
json = { git = "github.com/sidra-lang/json.sdr", version = "0.3.0" }
```

## Quick Example

### High-Throughput Flat-Tape `JsonDoc` API (`v0.3.0`)

```sidra
use std.result.{Ok, Err}
use std.str.{intToStr}
use json.{parseDocStrResult, docRoot, docLen, docObjectFind, docInt, docStr, docToValue, stringifyPretty}

def main(): Void = {
    let raw = "{\"name\":\"sidra\",\"ver\":3,\"tags\":[\"fast\",\"verified\"]}";
    match parseDocStrResult(raw) {
        Ok(doc) -> {
            let root = docRoot(doc);
            printLn("fields: " + intToStr(docLen(doc)));
            match docObjectFind(doc, root, "name") {
                Some(idx) -> printLn("name: " + docStr(doc, idx)),
                None -> (),
            };
            printLn(stringifyPretty(docToValue(doc)))
        },
        Err(msg) -> printLn(msg),
    }
}
```

### `std.codec.Value` & Typed Decoders

```sidra
use std.result.{Ok, Err}
use json.{parse, stringifyPretty}

def main(): Void = {
    let raw = "{\"name\":\"sidra\",\"ver\":3}";
    match parse(raw) {
        Ok(v) -> printLn(stringifyPretty(v)),
        Err(msg) -> printLn(msg),
    }
}
```

## Compliance & Verification

- **Nicolas Seriot's [`JSONTestSuite`](https://github.com/nst/JSONTestSuite)** (`tools/json_test_decoder.sdr`):
  - `y_*.json` (must accept): **95/95 (100% PASS)**
  - `n_*.json` (must reject): **188/188 (100% PASS)**
  - `i_*.json` (implementation-defined): **35/35 handled with 0 crashes**
- **100% pure high-level Sidra** in `json.doc` & `json.doc_tape`: zero `Cell`, zero `while`, zero `unsafe`, zero raw `Ptr`, zero C FFI.
- **Z3-verified kernels** wired directly into production hot paths (`sidra verify --check-wired`).

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc json
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test --release
```
