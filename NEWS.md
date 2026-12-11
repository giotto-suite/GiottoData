# GiottoData 0.3.9 (in development)

## New
- `cosmx_mini_breast_multiomic` ([`cosmx_mini_breast_multiomic-v1`](https://github.com/drieslab/spatial-datasets/releases/tag/cosmx_mini_breast_multiomic-v1)): FOVs 137 and 138 of Bruker's CosMx Breast Cancer Multiomics run (Whole Transcriptome RNA and 64-plex Immuno-Oncology protein panels in the same cells), with 1,990 cells, 20,385 RNA features, 3,261,916 transcripts, 62 protein targets, 2 isotype controls and the two FOVs' CellComposite images, in the vendor flat-file layout (`rna/`, `protein/`)

## Changes
- `getSODBDataset()` converts the downloaded `.h5ad` with `GiottoConnect::anndataToGiotto()`; Giotto no longer provides `anndataToGiotto()`. GiottoConnect is in Suggests.

# GiottoData 0.3.8

## New
- `visiumhd_mini_crc`: a 400 um crop of 10x's Visium HD human colorectal cancer FFPE run, with 2, 8 and 16 um binned outputs, 806 segmented cells and the cropped images

# GiottoData 0.3.7

## New
- `cosmx_mini_colon_wtx`: one field of view (71) of NanoString's CosMx Whole Transcriptome human colon adenocarcinoma run (slide S0), with 1,752 cells over the full 20,378-feature panel and their transcripts, in the vendor flat-file layout. No morphology images

## Bug fixes
- `loadSubObjectMini("giottoPolygon")` returns overlaps in the current `overlapInfo` representation. The mini was saved with the intersection `SpatVector` overlaps that GiottoClass 0.4.7 replaced, and unwrapping does not convert them, so subsetting the polygon errored or silently cut the overlaps by point row. It is now passed through `updateGiottoPolygonObject()`

# GiottoData 0.3.6

## Bug fixes
- `loadSubObjectMini()` returns `spatialNetworkObj` and `nnNetObj` minis that match the installed class definition. Both files were written before the 0.6.0 igraph migration and still carry `@networkDT`/`@networkDT_before_filter` and `@igraph`, so callers received objects whose slots the current accessors do not read. They are now passed through `initialize()`, which is where GiottoClass keeps its in-class migration steps. Callers that wrapped the loader in `initialize()` themselves no longer need to; doing so remains harmless
- The `spatialGridObj` mini is a `spatialGridObj` rather than a bare `data.table`. `getSpatialGrid()` defaults `return_grid_Obj = FALSE`, so the generation script had always saved the `gridDT` alone. The grid contents are unchanged

# GiottoData 0.3.5

## Enhancements
- Manifest entries may record a `checksums` map, keyed by filename, holding the value a source published or that was computed at publishing time (`"<algo>:<hex>"`, md5/sha1/sha256/sha512). These are provenance — a note of which bytes an entry was written against, so anyone can confirm what they downloaded. They are not verified at runtime. Recorded for `xenium_mini_lung_ffpe`, `stereoseq_mini_mouse_eyeball` and `slideseq_cerebellum`
- The manifest validator rejects a checksum naming a file the dataset does not download, so a url cannot be changed while leaving a stale checksum behind

# GiottoData 0.3.4

## Bug fixes
- `listSODBDatasetNames()` and `listSODBDatasetExperimentNames()` checked for the python package as `"pysdob"`, a name that can never match, so pysodb was reported missing even when installed and a github install was attempted on every call
- `getSODBDataset()` no longer writes into the working directory. It wrote a hardcoded `./SODB_dataset_for Giotto.h5ad`, so running it from a package checkout left a large file in the repo, and a second call silently overwrote the first dataset's h5ad
- The SODB functions no longer reach into GiottoClass internals via `:::` (6 call sites). One passed an argument name that only worked by partial matching

## Enhancements
- New exported `giottoDataCache()` returns the directory datasets are downloaded into, and is the default `directory` for `getSpatialDataset()` and `getSODBDataset()`. Gives a supported way to locate, inspect and clear the cache
- The cache location is settable with `options(giottodata.cache = )`, or with `giottoDataCache(set = )`. Unset by default, in which case the standard per-user location is used. An unusable option value falls back to the default rather than erroring
- `getSODBDataset()` caches the fetched h5ad under `giottoDataCache("sodb")`, named after the dataset and experiment, and converts the cached copy on later calls. New `directory`, `force` and `verbose` params
- SODB python dependency checks go through `GiottoUtils::package_check()` and now also cover `anndata` and `squidpy`, which these functions require but never verified
- `env_name` defaults to `NULL` on all three SODB functions, using the configured giotto python path rather than a hardcoded `"giotto_env"`

# GiottoData 0.3.3

## Bug fixes
- Archive extraction stripped the wrapping folder from its record of extracted paths with a regex built from the folder name, so a wrapper whose name contained regex metacharacters left the record empty. Files landed correctly but the archive was treated as never extracted and re-downloaded on every call. The prefix is now removed exactly

# GiottoData 0.3.2

## New
- `xenium_mini_lung_ffpe`: 10X Xenium human lung cancer FFPE crop, 1531 cells and 541 features over a 425 um window, with the four `morphology_focus` OME-TIFFs
- `stereoseq_mini_mouse_eyeball`: Stereo-seq mouse eyeball crop (SAW 8.2.0, run C04687E314), a 1.2 mm window carrying the tissue, cellbin and adjusted cellbin `.gef`, two `.h5ad`, and the registered H&E

# GiottoData 0.3.1

## Enhancements
- `getSpatialDataset()` now expands archives at the root of the dataset directory, stripping a single wrapping folder if the archive has one, so the returned path is directly the vendor directory and callers never need to know the archive's internal shape
- Extraction drops macOS packaging noise (`__MACOSX/`, `.DS_Store`, `._*`), so a dataset mirroring a vendor's output layout does not carry resource forks
- The archive is removed once expanded, since it is redundant with its contents. `extract = FALSE` keeps the archive and skips expansion. A hidden `.gdata_extracted.json` records what each archive expanded to, so a dropped archive is not re-downloaded on the next call

# GiottoData 0.3.0

## Breaking changes
- `getSpatialDataset()` now defaults `directory` to a persistent per-user cache (`tools::R_user_dir("GiottoData", "cache")`) instead of `getwd()`, and writes into a `dataset`-named subdirectory of it

## New
- `xenium_mini_lung`: 10X Xenium Human Lung Cancer FFPE subset with multimodal segmentation, from [Zenodo 13207308](https://doi.org/10.5281/zenodo.13207308). Ships as an archive and is extracted on download

## Enhancements
- The spatial dataset manifest is now `inst/extdata/datasets.json` instead of `datasets.txt`. Multi-file categories are json arrays rather than `|`-delimited strings, and a dataset omits categories it has no data for instead of carrying an empty column
- New `listSpatialDatasetNames()` reports the datasets `getSpatialDataset()` can download, read from the manifest rather than a hardcoded list
- New `listSpatialDatasetCategories()` and a `getSpatialDataset(include =)` param to download only some categories of file
- `getSpatialDataset()` expands `.zip`/`.tar*` archives after downloading, for datasets the manifest marks with `"extract": true`. New `extract` param overrides the manifest either way. Re-running skips extraction when the contents are already present
- `getSpatialDataset()` now returns the dataset directory path (invisibly)
- `getSpatialDataset()` skips files that are already downloaded. New `force` param re-downloads them

## Internal
- Internal `.gdata_manifest_dev()` / `.gdata_manifest_write()` / `.gdata_manifest_validate()` let contributors edit the dataset manifest as a nested list rather than by hand-editing json. The writer owns the serialization contract and validates before writing. Not exported: the manifest format is internal
- Added a `testthat` suite. `test-manifest.R` asserts the shipped manifest is valid and that the writer round trips

## Bug fixes
- `getSpatialDataset()` raises R's 60 second download timeout to 3600 for the duration of a download, configurable with the new `timeout` param. Datasets over roughly 100 MB previously failed partway through on an ordinary connection. Note that `timeout` cannot be passed via `...`, as `download.file()` silently ignores it
- Restore `mini_seqFISH`, which was dropped from the dataset table in 525c51e while its name stayed in `getSpatialDataset()`'s accepted values, so it errored with `argument is of length zero`. Its source files were never removed
- Fix `sg_mini_kidney` manifest entry: the row had 3 of 5 fields so it was silently dropped when parsing, and its url 404'd

# GiottoData 0.2.16 (2024/11/19)

## New
- New visium_multisample mini object

# GiottoData 0.2.15

## Changes
- internal replacement of deprecated changeGiottoInstructions -> instructions

# GiottoData 0.2.14 (2024/07/24)

## Bug fixes
- fix `loadSubObjectMini()` loading of image subobjects. [#60](https://github.com/drieslab/GiottoData/issues/60)

## Changes
- code reorganization of mini subobject and mini gobject related functions

# GiottoData 0.2.13 (2024/05/31)

## Changes
- Mini Visium rebuilt for GiottoClass 0.3.2. DWLS results have are also now calculated

# GiottoData 0.2.12.0 (2024/05/22)

## Bug fixes
- fix onload image subobject reconnection when generated from dev directory as opposed to lib directory

## Breaking changes
- `gDataDir()` has been made an internal

## Enhancements
- Additional params can now be passed to `GiottoClass::loadGiotto()` from `loadGiottoMini()` through `...`
- `init_gobject` param for `loadGiottoMini()`

## New
- `generate_mini_subobjects()` for rebuilding the mini subobjects


# GiottoData 0.2.11.0 (2024/05/21)

## Changes
- Mini CosMx rebuilt for GiottoClass 0.3.1
- Mini Visium rebuilt for GiottoClass 0.3.1. Added both the "alignment" and "image" (H&E) images. "image" was also spatially re-aligned
- Mini starmap rebuilt for GiottoClass 0.3.1
