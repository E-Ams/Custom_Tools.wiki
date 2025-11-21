# PowerPoint to PDF Converter (`pptx_to_pdf.ps1`)

## Source Code
`[View Source Code](../tree/main/file_conversion_tools/pptx_to_pdf.ps1)`

## Purpose
This script automates the process of converting legacy and modern PowerPoint presentation files (`.ppt`, `.pptx`) into PDF format. It is designed to handle bulk operations involving nested directories. The script preserves the folder structure of the source directory when saving the PDFs to the destination directory.

## Prerequisites
* Microsoft PowerPoint must be installed and activated on the machine running the script, as it utilizes the PowerPoint COM object (`PowerPoint.Application`) to perform the conversion.

## Configuration
No manual code configuration is required. The script runs interactively.

## Usage
1.  **Run the Script**: Execute `pptx_to_pdf.ps1` in PowerShell.
2.  **Source Directory**: When prompted, paste the full path to the folder containing your PowerPoint files.
    * *Note:* The script creates a recursive list, so it will find files deep inside sub-folders.
3.  **Destination Directory**: Paste the full path where you want the PDFs saved.
    * If the directory does not exist, the script will ask if you wish to create it.
4.  **Confirmation**: A summary will appear showing the number of files found. Select **Yes** to begin conversion.
5.  **Processing**: The script will open a background instance of PowerPoint to process the files. Progress is displayed in the console.