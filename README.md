# LabFotonica_CTI

Scripts and methods used in the Photonics Laboratory at CTI Renato Archer.

Each entry lives in its own self-contained folder (code and `requirements.txt`). Raw data is not stored here.

## Catalog

| Name | What it does | Hardware | Status | Link |
|---|---|---|---|---|
| Laser + SMU fast wavelength sweep | Continuous laser sweep with one hardware trigger pulse per step; each pulse triggers one SMU reading, and the real wavelength of every pulse is read back from the laser | Agilent 8163B (81980A tunable laser), Keithley 2400-series SMU, GPIB | Used in the lab (2026-11) | [`measurements/laser-smu-fastsweep`](measurements/laser-smu-fastsweep) |
| Microscope Move Pro | GUI to move a Corvus stage and capture images from a USB camera (PyQt6). Fork of `pfjarschel/Microscope-Move-Pro` | Corvus stage, USB camera | Under development | [selleduardo/Microscope-Move-Pro](https://github.com/selleduardo/Microscope-Move-Pro) |

## Layout

```
measurements/   instrument control and data acquisition
```

New folders (`analysis/`, `software/`, `docs/`) are created when the first item for them exists. Folder and file names are lowercase, ASCII, kebab-case.

## Getting started

```
git clone git@github.com:selleduardo/LabFotonica_CTI.git
cd LabFotonica_CTI/measurements/laser-smu-fastsweep
pip install -r requirements.txt
jupyter lab
```

Measurement notebooks that talk to instruments also need a VISA backend with a GPIB interface (for example NI-VISA).

## License

[GPL-3.0](LICENSE).

## Maintainer

[selleduardo](https://github.com/selleduardo)
