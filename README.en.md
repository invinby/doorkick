DoorKick teaches the basics of networking, scripting, and information security through examples.

[Русский](README.md) · **English**

## Read or build the book

[Open the PDF](DoorKick_Hardcore_BLUE_COMPLETE.pdf) or [read the Markdown source](DoorKick_Hardcore_COMPLETE.md). Both are in Russian.

To rebuild the PDF, run these commands from the repository root:

```powershell
python -m pip install -r requirements.txt
python DoorKick_Hardcore_build.py
```

## Requirements

The build needs Python, `reportlab`, `pypdf`, and the Arial, Georgia, and Consolas fonts.

## Limitations

The build script looks for fonts in `C:/Windows/Fonts`. On macOS or Linux, set the font directory in the script. The exercises are intended for training labs.

See [LICENSE](LICENSE) for distribution terms.
