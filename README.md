# FIN-DSP/fin-dsp-presets-milk

MilkDrop `.milk` presets for the FIN-DSP MOD Radio **projectM** visualizer — the alternate engine to butterchurn.

- `milk/` — 895 `.milk` preset files, the **projectM Cream of the Crop** set, sourced from [zz-plant/stims](https://github.com/zz-plant/stims) (`public/milkdrop-presets/libraries/projectm-cream-of-the-crop`). Curated for projectM; each file is the original MilkDrop preset text.
- `milk-index.json` — `{version, count, source, presets: [{name, file}]}`. The player fetches this index, then fetches each `.milk` file on demand from `raw.githubusercontent.com`.

The player loads presets as text and passes them to projectM (Koel's `koel_projectm_load_preset`, which takes preset data as a string — no VFS needed). The butterchurn JSON library lives separately in [FIN-DSP/fin-dsp-presets](https://github.com/FIN-DSP/fin-dsp-presets); the two libraries are independent.

## License

MilkDrop presets are the work of their original authors, distributed here as collected by stims/projectM. See the source repo for attribution. The projectM engine itself is LGPL-2.1.
