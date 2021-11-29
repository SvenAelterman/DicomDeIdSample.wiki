## Concept

The local client is a .NET Core 3.1 executable that can be run on a local computer to perform the same de-identification that would be performed by the Azure Function.

## Prerequisites

Get the .NET Core 3.1 runtime from Microsoft: https://dotnet.microsoft.com/download/dotnet/3.1

You only need the base .NET Core 3.1 runtime; no need for the ASP.NET Core or Desktop runtime.

## Usage

`.\DicomDeId.exe "<path_to_idmap>\idmap.csv" "<path_to_source_files>"`

### ID Map CSV File

Provide a path (absolute or relative from the working directory) to a CSV file. The CSV file should contain two columns (with or without a column header):

1. The subject's study ID

    This is the value that will be put in DICOM tag (0010,0020) after de-identification.

2. The subject's current patient ID as found in DICOM tag (0010,0020).

### Source File Path

The path to a folder containing the DICOM files. Only DICOM files with the .dcm extension will be processed.

## Output

The original DICOM files will not be modified. Instead, the de-identified DICOM files will be placed in an output directory adjacent to the input directory and with the suffix `-Output`.

For example, if you provide `C:\DICOM\TestFiles` as the source path, the output will be in a folder `C:\DICOM\TestFiles-Output`. The directory structure of the source path will be recreated in the output path.

In addition, a uidmap.csv file will be created in the source directory. This file contains the DICOM UID tag values that were de-identified as well as the de-identified values. This file can be used to re-identify the original DICOM files.

## Example

`.\DicomDeId.exe "C:\DICOM\ID files\idmap.csv" C:\DICOM\TestFiles`

Notes:

* Arguments must be enclosed between double quotes (`"`) if there is a space or other special character.
* The ID map CSV file may but is not required to be in the source path.

## PHI in Filenames

This tool will not modify file names. If the file or folder names contain identifying information, consider renaming them before or after running this tool.