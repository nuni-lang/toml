# nuni/toml

Reads and writes files of settings in [TOML](https://toml.io) 1.1, in [nuni](https://github.com/nuni-lang/nuni).

```sh
nuni add github.com/nuni-lang/toml
```

```nuni
module Main exposing (main)

import Toml


type alias Settings =
    { port : Int, name : Maybe String }


main : String
main =
    case Toml.decode "port = 8080\n" of
        Ok settings ->
            "Port " ++ String.fromInt (portOf settings)

        Err error ->
            Toml.errorToString error


portOf : Settings -> Int
portOf settings =
    settings.port
```

A date is read as `Date`, `Time` or `Instant`. `Toml.Value` is for a file whose shape is not known. It passes
[toml-test](https://github.com/toml-lang/toml-test).

All of it: `nuni doc Toml` and `nuni doc Toml.Value`.

## Where it is made

This repository is written from [`packages/toml`](https://github.com/nuni-lang/nuni/tree/master/packages/toml) of nuni, where its issues and
changes belong. nuni is an alpha version, so both may change.

`tests/toml-test.json` is made of toml-test, under [its licence](tests/toml-test-LICENSE). It is under the [MIT licence](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), as you like.
