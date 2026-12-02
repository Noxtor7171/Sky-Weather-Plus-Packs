# Sky & Weather Plus — source repository

Single source repository for the five CurseForge resource-pack variants. Each
pack has its own folder below with the full source, `LICENSE`, `CHANGELOG.md`,
`icon.png` and `build.sh`.

| CurseForge name | Folder | Former name | Variants |
|---|---|---|---|
| Thicker Clouds | `Thicker-Clouds/` | Vanilla Clouds+ | `1.1_1.21.9-26.3`, `1.1_1.6.1-1.21.8` |
| Luminous Moon | `Luminous-Moon/` | Vanilla Moon+ | `1.1_1.21.9-26.3`, `1.1_1.6.1-1.21.8` |
| Warmer Rain | `Warmer-Rain/` | Vanilla Rain+ | `1.1_1.21.9-26.3`, `1.1_1.6.1-1.21.8` |
| Denser Snow | `Denser-Snow/` | Vanilla Snow+ | `More`, `Less`, `Clear`, `Balanced` × both MC ranges |
| Brighter Sun | `Brighter-Sun/` | Vanilla Sun+ | `1.1_1.21.9-26.3`, `1.1_1.6.1-1.21.8` |

On CurseForge all five are published as **one project with separate files**;
this repository is the single `Source` link for that project. The original
per-pack GitHub repositories remain available for each pack individually.

## Building

Each folder is self-contained:

```sh
cd Thicker-Clouds
sh build.sh 1.1_1.21.9-26.3
```

The script zips the contents of `src/<variant>/` into `dist/<variant>.zip`
without a root folder.
