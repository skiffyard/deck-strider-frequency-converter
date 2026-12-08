# Installing the deck

Requires Jennifer 0.29.0 or newer and `@deckyard/forensicgenetics`.

## With jvc

```sh
jvc add "@skiffyard/strider" "^0.4.0"
jvc install
```

jvc resolves both decks from the registry and pulls in
`@deckyard/forensicgenetics` with this one.

`jvc install` pins what it resolved in `camcorder.lock`, so an install on
another machine gets the same versions.

## By hand

The vendor tree is a plain directory layout. Copy `src/` from a checkout or a
release archive (`skiffyard-strider-<version>.tar.gz`):

```sh
mkdir -p vendor/skiffyard/strider vendor/deckyard/forensicgenetics
cp path/to/deck-strider-frequency-converter/src/*.j vendor/skiffyard/strider/
cp path/to/deck-forensicgenetics/src/*.j            vendor/deckyard/forensicgenetics/
rm -f vendor/*/*/*_test.j
```

```
your-project/
  app.j
  vendor/
    skiffyard/
      strider/
        strider.j
    deckyard/
      forensicgenetics/
        forensicgenetics.j
        kinship.j
        pedigree.j
        lineage.j
```

The tree is flat: `@skiffyard/strider/` expands to the package-named entry
`strider/strider.j`.

```jennifer
import "@skiffyard/strider/" as strider;
import "@deckyard/forensicgenetics/" as forensics;
```

The vendor root is `--vendor DIR`, else `JENNIFER_VENDOR`, else the nearest
`vendor/` above the program.

## Working in this repository

The checkout has its own git-ignored `vendor/`. `tools/vendor-deps.sh` fills it
from the manifest: `[decks]` gives the constraint, the registry the release,
and it vendors the highest satisfying release tag. CI runs the same script
because its interpreter image has no jvc. Then, from the deck root:

```sh
jennifer test src/strider_test.j
jennifer run examples/readtable.j
```
