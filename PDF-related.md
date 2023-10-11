## Compress a PDF

To compress a PDF file in Ubuntu, you can use the `ghostscript` command, which is a powerful tool for working with PDFs. If you don’t have it installed yet, you can install it using the following command:

```bash
sudo apt update
sudo apt install ghostscript
```

After installing `ghostscript`, you can compress a PDF using the following command:

```bash
gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook -dNOPAUSE -dQUIET -dBATCH -sOutputFile=output.pdf input.pdf
```

Here, `input.pdf` is the file you want to compress and `output.pdf` is the name you want to give to the compressed file.

Explanation of the options used:

- `-sDEVICE=pdfwrite`: Use the pdfwrite device (intended to produce optimized, scalable PDF output).
  
- `-dCompatibilityLevel=1.4`: Set PDF compatibility to 1.4.
  
- `-dPDFSETTINGS=/screen`: Sets the PDF settings to `/screen`, which is a predefined setting that creates a low-resolution PDF suitable for viewing on a screen. There are also other settings you can use:
  - `/screen`: creates low-resolution PDFs (72 dpi images)
  - `/ebook`: creates medium-resolution PDFs (150 dpi images)
  - `/printer`: creates high-resolution PDFs (300 dpi images)
  - `/prepress`: creates high-quality PDFs (300 dpi images, color preserving)
  
- `-dNOPAUSE -dQUIET -dBATCH`: These options suppress interactive prompts and status messages, making the operation more suitable for batch processing and scripting.