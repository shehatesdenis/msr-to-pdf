# MSR to PDF

**PHYWE measure 4** → Python · Matplotlib → **A4 PDF**

Turn a measurement into a landscape plot with axis labels and units. Process one recording, several selected files or an entire experiment folder.

## Convert a recording

Download [msr_to_pdf.sh](msr_to_pdf.sh) into a writable directory. On macOS or Linux, run it with Bash and Python 3 available.

```bash
bash msr_to_pdf.sh experiment.msr
```

Enter an output folder name when prompted. The script creates the folder next to the script and prints its path when conversion finishes.

## Batch examples

| Input | Command |
| --- | --- |
| Two recordings | `bash msr_to_pdf.sh first.msr second.msr` |
| A directory | `bash msr_to_pdf.sh ./measurements` |
| A path with spaces | `bash msr_to_pdf.sh "Lab 3/run 1.msr"` |

## Environment

The Bash wrapper unpacks its embedded Python converter and uses pip to install Matplotlib if missing. To keep dependencies local, activate a virtual environment before running the script.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install matplotlib
```
