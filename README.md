# MG5-FMNLO

MG5 v3.4.2 with small changes for use with FMNLO v2.0.
FMNLO v2.0 was written for the MG5 3.4 series, so this copy starts from the original v3.4.2 release and changes some files.

## Changes

1. Separate subprocesses

    FMNLO needs to know the flavour of every outgoing parton, because each flavour fragments with its own fragmentation function. MG5 normally merges subprocesses that have the same diagrams up to the quark flavour (for example `u u~ > u u~` and `d d~ > d d~`) into one, and then only the flavours of the first one are kept.
    To stop this, `HelasMatrixElement.__eq__` in `madgraph/core/helas_objects.py`, which MG5 uses to decide whether two subprocesses are identical, returns `False` instead of `True` (line 3486 of the original file). FMNLO's `mgen/mgen.sh` asks you to make this edit by hand; here it is already made.

## Citation

If you use this code, cite the MadGraph5_aMC@NLO paper:
```
@article{Alwall:2014hca,
    author = "Alwall, J. and Frederix, R. and Frixione, S. and Hirschi, V. and Maltoni, F. and Mattelaer, O. and Shao, H. -S. and Stelzer, T. and Torrielli, P. and Zaro, M.",
    title = "{The automated computation of tree-level and next-to-leading order differential cross sections, and their matching to parton shower simulations}",
    eprint = "1405.0301",
    archivePrefix = "arXiv",
    primaryClass = "hep-ph",
    reportNumber = "CERN-PH-TH-2014-064, CP3-14-18, LPN14-066, MCNET-14-09, ZU-TH-14-14",
    doi = "10.1007/JHEP07(2014)079",
    journal = "JHEP",
    volume = "07",
    pages = "079",
    year = "2014"
}
```