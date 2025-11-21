## Source Code :open_file_folder:
>:link: [zip_folders_individually.ps1](../tree/main/folder_management_tools/zip_folders_individually.ps1)

## Purpose :bulb:
This script simplifies the archiving process by taking a parent directory and compressing every immediate sub-folder into its own distinct `.zip` file. This is useful when you need to archive multiple projects simultaneously but keep them separate, rather than combining them into one large archive.

## Prerequisites :pushpin:
* **7-Zip** must be installed on the system.

## Configuration :memo:
**Important:** Before running the script for the first time, you must ensure the script knows where 7-Zip is installed.

1.  Open `Zip_Folders_Individually.ps1` in a text editor (like Notepad or VS Code).
2.  Locate the configuration block at the top of the file:
    ```powershell
    # --- Configuration ---
    # Set the path to your 7-Zip executable
    $7zipPath = "C:\Program Files\7-Zip\7z.exe"
    # --- End Configuration ---
    ```
3.  Ensure `$7zipPath` points to the correct location of `7z.exe` on your computer.

## Usage :computer:
1.  **Run the Script**: Execute `Zip_Folders_Individually.ps1` in PowerShell.
    >*Check:* If 7-Zip is not found at the configured path, the script will alert you and exit.
2.  **Target Directory**: When prompted, paste the full path of the directory containing the folders you wish to compress.
3.  **Review**: The script will generate a visual list (tree structure) of the folders it intends to compress.
4.  **Confirmation**: Select **Yes** to proceed.
5.  **Processing**: The script utilizes the 7-Zip command line interface to zip the folders. The resulting `.zip` files are saved in the same directory as the original folders.