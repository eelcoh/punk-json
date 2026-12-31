# punk-json: Elm-style JSON for punk-lang

`Decode`, `Encode`, and `Value` as Elm's `Json.Decode` and `Json.Encode`,
written in punk itself. Decoders are written by hand: what the JSON looks like
is part of the program, nothing is derived from a type.

The single source of truth for `src/Value.punk`, `src/Decode.punk`, and
`src/Encode.punk` is [`packages/json/`](https://github.com/eelcoh/punk/tree/main/packages/json)
in `eelcoh/punk`. Apps keep `Json` automatically without listing it; packages
that need JSON depend on a tagged release of this repository by URL and hash.

## Using from a package

In `punk.toml`:

```toml
[packages]
Json = "https://github.com/eelcoh/punk-json/releases/download/v1.0.1/<hash>.tar.zst"
```

Then import the modules in your package source:

```punk
import Json.Value as Value
import Json.Decode as D
import Json.Encode as E

type alias Link =
    { url : Str, created : Int }

link : D.Decoder Link
link =
    D.map2 (fn url created = { url, created })
        (D.field "url" D.string)
        (D.field "created" D.int)

encodeLink : Link -> Str
encodeLink l =
    E.object [("url", E.string l.url), ("created", E.int l.created)]
        |> E.encode 0
```

| Module | What |
|--------|------|
| `Value` | the type `Value` (`JNull`, `JBool`, `JNumber Str`, `JString`, `JArray`, `JObject`), `Value.parse : Str -> Result Value Str`, `Value.encode : Int -> Value -> Str` |
| `Decode` | `Decoder a`, `Error`, `decodeString`, `decodeValue`, `errorToString`; `string int float dec bool null value`; `list keyValuePairs field at index maybe nullable oneOf`; `succeed fail map map2 ... map8 andMap andThen lazy` |
| `Encode` | `encode`, `string int float dec bool null list object dict` |

Differences from Elm:

- The modules are `Decode` and `Encode` of the package `json` (`import Json.Decode as D`), not `Json.Decode`: Roc reserves the name `Json`.
- `D.andMap` (from `elm-community/json-extra`) needs a function curried by hand, one `fn` in parentheses per field:
  `D.succeed (fn title = (fn body = { title, body })) |> D.andMap (D.field "title" D.string) |> D.andMap (D.field "body" D.string)`.
  Up to eight fields, `map2` to `map8` are simpler.
- `D.lazy (fn _ = tree)` makes a recursive decoder, as in Elm; its function gets `{}` rather than `()`.
- A number keeps its text (`JNumber "2.5e3"`): `D.int` reads it as a 64-bit integer, `D.float` as an `F64` and `D.dec` as an exact `Dec` (`12.50`), so a large integer or an amount of money is never rounded.
- `Encode.float` gives `null` for NaN and the infinities, as Elm does.

The parser is strict JSON (RFC 8259): no comments, no trailing commas, no
leading zeros, `\u` escapes with surrogate pairs, and text that must be UTF-8.
Arrays and objects nest at most 128 levels deep.

## Check and publish

```sh
punk check --schema punk.toml
find src test -type f -name '*.punk' -exec punk fmt --check {} +
punk test test/PackageTest.punk
punk bump --check --tag v1.0.0 --initial
```

To release a new version after syncing `src/*.punk` from `eelcoh/punk`'s
`packages/json/`:

```sh
punk bump
git commit -am "Release <version>"
git tag v<version> && git push origin main v<version>
```

`.github/workflows/release.yml` verifies the version bump against the previous
release (`punk bump --check`), checks formatting, runs `test/PackageTest.punk`,
bundles `src/main.roc` with `punk bundle`, and attaches `<hash>.tar.zst` to the
GitHub release. Then update `packages/json/published.txt` in `eelcoh/punk`.
