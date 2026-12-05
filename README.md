# MG4FMNLO

MG5 v3.4.2 with small changes for use with FMNLO v2.0.

FMNLO v2.0 was written for the MG5 3.4 series, so this copy starts from the original v3.4.2 release and changes some files.

## Changes

Every change is marked in the code by `FMNLO change:` or `beam-PDF change:` and ends with `end of ... change`. Replaced lines are kept as comments.

### Separate subprocesses

FMNLO needs to know the flavour of every outgoing parton, because each flavour fragments with its own fragmentation function. MG5 normally merges subprocesses that have the same diagrams up to the quark flavour (for example `u u~ > u u~` and `d d~ > d d~`) into one, and then only the flavours of the first one are kept.
To stop this, `HelasMatrixElement.__eq__` in `madgraph/core/helas_objects.py`, which MG5 uses to decide whether two subprocesses are identical, returns `False` instead of `True` (line 3486 of the original file). FMNLO's `mgen/mgen.sh` asks you to make this edit by hand; here it is already made.

### A different PDF for each beam

In pA collisions, beam 1 needs a proton PDF and beam 2 a nuclear PDF. The original MG5 uses one PDF set for both beams; a second set in `lhaid` is used only for PDF reweighting.
`Template/NLO/Source/setrun.f`, which reads the run card at the start of every job, now takes a second set in `lhaid` as the PDF of beam 2 when `reweight_pdf` is `False False`, and writes the names of both sets in the job log. `Template/NLO/Source/PDF/pdg2pdf_lhapdf6.f`, which gives the PDF of a parton in a beam, then uses the second set for beam 2 and the first set for beam 1. $\alpha_s$ is always taken from the first set. With one set, MG5 works as before.

The change is in MG5's NLO fixed-order mode, which is the mode FMNLO uses; the LO and the NLO parts of an FMNLO grid both come from this run, so both use the two sets. MG5's LO-only mode (MadEvent) is not changed, and FMNLO does not use it. The second set cannot also be used for PDF reweighting (`reweight_pdf True`, extra weights from the members of a set for the PDF uncertainty). FMNLO's run card has this reweighting switched off, so FMNLO grids are not affected.

To use a different PDF for each beam, put these lines in the module's `proc.run`:
```
set lhaid 100000 102100
set reweight_pdf False False
```
here nCTEQ15 proton on beam 1 and nCTEQ15 He4 on beam 2; both sets must be installed in LHAPDF 6.

### No FastJet banner in the grid

FastJet prints a banner (lines starting with `#---`) to the job log the first time it clusters jets. FMNLO's `mgen/mgen.sh` copies the x and Q grid from this log into the `.fmg` file, so the banner can end up inside the grid. FMNLO then cannot read the file, and the banner has to be removed by hand with `sed -i '/#---/,/#---/d'`.

To stop this, `amcatnlo_transfer_input_particles` in `Template/NLO/SubProcesses/fastjetfortran_madfks_core.cc` (used with MG5's built-in fjcore) and in `Template/NLO/SubProcesses/fastjetfortran_madfks_full.cc` (used with an external FastJet) now switches the banner off before any clustering.

## Cite

If you use this code, cite [arXiv:1405.0301](https://arxiv.org/abs/1405.0301) with the following BibTex info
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
