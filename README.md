# PDF Manager Pro

PDF Manager Pro is a Streamlit web application for working with PDF files and selected office and image formats. It accepts files through the browser and returns processed files for download.

## Main features

The application exposes these tool groups from the sidebar:

- **Convert:** PDF to Word, Excel, PowerPoint, or images; Word, Excel, or PowerPoint to PDF; and multiple images to PDF.
- **Edit:** Add text or images, add watermarks, and add page numbers. Editing tools include page previews and page selection.
- **Organize:** Merge, split, rearrange, extract, and rotate PDF pages, and compress PDFs.
- **Annotate:** Add highlights, underlines, strikeouts, squiggly underlines, sticky notes, text boxes, stamps, and shapes.
- **Security:** Add or remove PDF passwords, inspect encryption and permissions, add a visual signature, compress a PDF, and generate a file hash.
- **OCR:** Extract text from PDFs and images and create searchable-PDF output.

The configured maximum upload size is 100 MB, and page previews are limited to 20 pages.

## Technology stack

- Python
- Streamlit
- PyMuPDF (`fitz`) for PDF rendering and manipulation
- Pillow, NumPy, and OpenCV for image processing
- Tesseract through `pytesseract` for OCR
- pandas and openpyxl for spreadsheet handling
- python-docx for Word files
- python-pptx for PowerPoint files
- cryptography is included for security-related functionality

Python dependencies are listed in `requirements.txt`. Additional Linux libraries are listed in `packages.txt`.

## Run locally

From the repository root, install the declared Python dependencies:

```bash
python -m pip install -r requirements.txt
```

Start the Streamlit application with:

```bash
streamlit run app.py
```

The application creates a local `temp/` directory at runtime. OCR also requires an available Tesseract executable, but this repository does not declare an installation step for that executable.

## Current limitations

- The repository currently does not pass a Python syntax check. `pages/ocr_page.py` ends an unfinished `try` block in `_render_searchable_pdf_tool`, so the application cannot be launched successfully until that syntax error is fixed.
- No automated test files are included.
- The OCR implementation calls Tesseract with the hard-coded `eng` language even though the UI and configuration list additional languages.
- The security page labels its signature feature as a visual signature; it is not a cryptographic or legal digital signature.
- Conversion and OCR are text-oriented implementations. Complex document layout, tables, images, and formatting may not be preserved.
- The application processes uploaded files in the running Streamlit process. The repository does not document authentication, access control, retention, or server-side isolation.

## Security reminders

Treat uploaded PDFs and office files as sensitive. Run the application only in a trusted environment, avoid exposing it publicly without adding authentication and transport protection, and remove temporary files according to the deployment environment's retention policy. Do not describe the visual signature feature as a legal digital signature.
