# MRC XZ Reslicer

A Jupyter notebook for reslicing MRC image stacks from XY planes to XZ planes without loading the entire file into RAM. Designed for large cryoelectron microscopy datasets.

## Requirements

- Python 3.7+
- `mrcfile`
- `numpy`

Install dependencies:
```bash
pip install mrcfile numpy
```

## Usage

1. Open `reslice_xz.ipynb` in Jupyter.
2. In **Cell 2**, set:
   - `input_path` — path to your input MRC file
   - `output_path` — path for the resliced output MRC file
   - `first_y` / `last_y` — Y row range to include (set to `None` for all rows)
3. Run all cells.

## What it does

- Opens the MRC file using memory-mapping so only one Y row is in RAM at a time.
- Each output slice is one XZ plane (shape: `n_Z × n_X`) at a fixed Y position.
- Voxel size is preserved and reoriented in the output header (Y and Z spacings are swapped).

## License

MIT
