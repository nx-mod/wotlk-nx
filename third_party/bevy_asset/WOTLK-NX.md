# bevy_asset for wotlk-nx

bevy_asset 0.18.1 from crates.io, with upstream's asset-flush patch (`BENILLA.md`) and one wotlk-nx change: on
`target_os = "horizon"` the file asset reader takes the path it takes on Windows (`src/io/file/file_asset.rs`,
`Cargo.toml`), so async-io, whose reactor (polling, rustix) has no Horizon support, is not built. Files are still read
through async-fs on its thread pool. Its root defaults to `sdmc:/wotlk-nx` there (`src/io/file/mod.rs`), since
`current_exe` is unsupported on the Switch. Nothing else differs beyond those two patches.
