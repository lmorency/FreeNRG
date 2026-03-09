# FreeNRG – Unified Free Energy Framework for Molecular Docking

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

**FreeNRG** is a Python package that provides a unified free energy pipeline bridging [FlexAID∆S](https://github.com/lmorency/FlexAIDdS) entropy-aware docking with NRGRank virtual screening.

It ports key thermodynamic components from the FlexAID∆S C++ engine into reusable Python modules, enabling end-to-end free energy workflows from a single interface.

## Features

- **StatMechEngine** – Python port of `statmech.cpp` (partition functions, WHAM, thermodynamic integration)
- **ShannonThermoStack** – Python port of `ShannonThermoStack.cpp` (Shannon configurational entropy)
- **TorsionalENM** – Python port of `tencm.cpp` (backbone flexibility via elastic network model)
- **CFScorer** – Python port of `cffunction.cpp` (complementarity function scoring)
- **FlexAIDBridge** – Subprocess wrapper for the FlexAID C++ binary
- **NRGRankBridge** – Direct Python integration with NRGRank

## Installation

```bash
pip install freenrg
```

## Quick Start

```python
from freenrg.pipeline import FreeNRGPipeline, FreeNRGConfig, DockingMode

# FlexAID docking mode
config = FreeNRGConfig(
    mode=DockingMode.FLEXAID,
    flexaid_binary="/path/to/FlexAID",
    receptor_pdb="receptor.inp.pdb",
    ligand_inp="ligand.inp",
    binding_site="cleft.pdb",
)

pipeline = FreeNRGPipeline()
result = pipeline.run(config)
print(f"deltaG = {result.delta_G:.2f} kcal/mol")
```

## Related Projects

- [FlexAID∆S](https://github.com/lmorency/FlexAIDdS) – Entropy-aware molecular docking engine (C++/Python)
- [NRGsuite](https://github.com/NRGlab) – NRG lab tools for structural bioinformatics

## Publications

1. **FlexAID core:** Gaudreault & Najmanovich (2015). J. Chem. Inf. Model. 55(7):1323-36. [DOI: 10.1021/acs.jcim.5b00078](https://doi.org/10.1021/acs.jcim.5b00078)
2. **NRGsuite plugin:** Gaudreault, Morency & Najmanovich (2015). Bioinformatics 31(23):3856-58. [DOI: 10.1093/bioinformatics/btv458](https://doi.org/10.1093/bioinformatics/btv458)

## License

**Apache License 2.0** – Free for commercial use, modification, distribution.

See [LICENSE](LICENSE) for full terms.

## Support

**Issues:** https://github.com/lmorency/FreeNRG/issues

**NRGlab:** https://github.com/NRGlab | http://biophys.umontreal.ca/nrg/

**Lead Developer:** Louis-Philippe Morency | Université de Montréal
