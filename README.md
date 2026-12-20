# bencoding-flake

A Nix flake that provides [bencoding](https://pypi.org/project/bencoding/), a pure-Python encoder/decoder for bencode, the serialization format BitTorrent uses for `.torrent` metadata and wire-protocol messages.

## Outputs

- `overlays.default` — adds `python3Packages.bencoding` to the package set you apply it to.
- `packages.<system>.update-version` and `packages.<system>.update-branches` — maintenance outputs.
- `checks.<system>.bencoding` and `checks.<system>.formatting` — build and formatting checks.
- `formatter.<system>` — this repository's formatter.

## Consuming

```nix
pkgs = import nixpkgs {
  inherit system;
  overlays = [ inputs.bencoding.overlays.default ];
};

python = pkgs.python3.withPackages (ps: [ ps.bencoding ]);
```

The package is available on `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`.

See [LICENSE.md](LICENSE.md) for licensing and copyright, and [NOTICE.md](NOTICE.md) for the terms of upstream and distributed artifacts.
