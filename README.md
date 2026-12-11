# PTPI-GPR: Simulation and Label-Generation Examples

## Files

- **`gprMax_in_File.in`**: A gprMax input template defining the computational domain, grid, excitation and antenna configuration. Replace the geometry and material filenames and adjust the simulation settings for your data before running.

- **`material_example.txt`**: Defines example material properties, with the entry order corresponding to the RGB mapping in `generateLabel.py`. RGB values `(231,191,200)`, `(234,217,153)` and `(0,0,0)` represent steel, PVC and air, respectively.

- **`generateLabel.py`**: Converts RGB geometry images to permittivity values using the material table, then applies lateral averaging to generate depth-domain labels. Set the material-file paths and use `--help` to configure image count, depth samples, lateral range, sampling step, averaging width and group selection for your data.

- **`cavity examples/`**: Provides cavity examples: `*_W.png` are RGB geometry images, `*.h5` are voxel geometry files, and `*_B.png` are B-scan images.

- **`pipeline examples/`**: Provides pipeline examples using the same file conventions as the cavity examples. The provided pipeline scenes do not contain water-filled pipe interiors.

## Citation

If you use these materials, examples or label-generation code, please cite the associated paper:

**Physics-informed quantitative detection and geometric characterization of underground targets in urban roads through GPR-based permittivity inversion**

**Journal:** Measurement

The formal citation and publication link will be added after acceptance.
