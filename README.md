<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# textfileanalyzer

Tkinter desktop tool to inspect a text file: search for a word, sort lines, filter lines on keywords and compare two files.

## Features

- Open a `.txt` file with the **Open File** button or drag and drop
- Search for a word and keep matching lines
- Sort lines alphabetically
- Keep lines containing one of several comma-separated keywords
- Compare two files and show the differences as a unified diff

## Requirements

- Python 3 with Tkinter
- `tkinterdnd2` for drag and drop

## Installation

```bash
pip install tkinterdnd2
```

## Usage

```bash
python fileanalyzer.py
```

Drag a `.txt` file onto the text area (or click **Open File**), then use **Search Word**, **Sort Lines**, **Filter Lines** or **Compare Files**. Each action replaces the content shown in the text area.
