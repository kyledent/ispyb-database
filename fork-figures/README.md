# ISPyB: a wider BLSample.support

This fork widens `BLSample.support` from 50 to 255 characters, so the column can hold a cryo-EM
grid's full description: its material, foil, mesh and hole size, for example
`Quantifoil gold, Holey carbon, 300 mesh, R 1.2/1.3`.

![Length of grid descriptions](figures/support_lengths.svg)

Of the 1,512 descriptions that a sample-shipping form's options can produce, 711 fit in 50
characters and 801 do not; the longest is 79.

| Length | Descriptions |
|---|---|
| 50 characters or fewer | 711 |
| 51 to 79 characters | 801 |
| All | 1,512 |

It is one part of a scheme that carries grid details from sample shipping to the microscope:

![Grid details from sample shipping to the microscope](figures/scheme_overview.svg)

## Documents

| Document | What it covers |
|---|---|
| [SCHEME.md](SCHEME.md) | The whole scheme across the three forks: data path, files, deployment order, what is not covered |
| [CHANGES.md](CHANGES.md) | What this fork changes and how it was tested |
| [MANIFEST.md](MANIFEST.md) | Every figure, the function that draws it, and the command that regenerates it |

## Branches

| Branch | Purpose |
|---|---|
| [`blsample-support-length`](https://github.com/kyledent/ispyb-database/tree/blsample-support-length) | The change itself, kept ready for review |
| [`fork-figures`](https://github.com/kyledent/ispyb-database/tree/fork-figures) | The change plus this folder |
