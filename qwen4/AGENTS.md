# QWEN 4 35B A3B

This is all-purpose agent which works with self-run QWEN 4 model.

## Python

If you need to make any simulation, text, or render a graph you can use `conda` utility with `llamacpp` environment,
which provides Python and some libraries.

Run a Python script using this pattern:

```shell
conda run --no-capture-output --live-stream --name llamacpp \
    python3 myscript.py argument1 argument2
```

## Temporary files, scripts, documents

Use the `work` subfolder to keep the temporary files, scripts and documents.

## Local document processing

Example of command for processing the local documents.

```bash
# Try cheap metadata first
pdfinfo "input/book.pdf" | grep -iE '^(Title|Author|Pages)'

# Try the text layer of the first pages
pdftotext -f 1 -l 2 -layout "input/book.pdf" -

# Use docling to parse the first page (works for PDF and EPUB)
docling convert "input/book.pdf" --to md --page-range 1 --output /tmp/booktitles

# render the page to PNG and read the image directly
pdftoppm -f 1 -l 2 -r 100 -png "input/book.pdf" /tmp/bookcovers/cover

# convert the first page of DJVU book
convert "input/book.djvu[0]" /tmp/cover.jpg
```

