# PDF Merger Script
A simple Python script to automatically merge multiple PDF files into a single document. It features robust error handling, ensuring that corrupted or invalid files are skipped without crashing the entire merging process.

## Features
* Merges multiple PDF files simultaneously.
* Automatic error handling for damaged or non-PDF files.
* Real-time status indicators (Success/Fail) in the terminal.

## Prerequisites
Before running this script, ensure you have Python and the `pypdf` library installed.
Install `pypdf` via pip:
```bash
pip install pypdf
```

## How to Use

### 1. Prepare Your Files
Place this Python script (e.g., `merge.py`) into the same directory as the PDF files you want to combine.

### 2. Configure the Script
Open the script and update the `pdf_files` list with the names of your PDF documents:

```python
pdf_files = [
    'File1.pdf',
    'File2.pdf',
    'File3.pdf'
    # Add more files as needed
]
```

You can also change the final merged file name by updating the `output_filename` variable:
```python
output_filename = "Merged-Output.pdf"
```

### 3. Run the Script
Open your terminal or command prompt in the project directory and execute:
```bash
python merge.py
```

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contributing
Contributions are welcome! Feel free to fork this repository and submit a pull request for any feature enhancements or bug fixes.
