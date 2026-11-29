\# COBOL File Conversion



\## Project Description

A COBOL application that converts unsorted client records into sorted output records using file processing, county validation, and record sorting.



\## Features

\- Reads client records from a sequential input file.

\- Validates county names using a predefined table.

\- Separates valid and invalid records.

\- Rearranges client names with surname first.

\- Sorts records by county number and client name.

\- Writes valid records to `SCLIENTS.dat`.

\- Writes invalid records to `ERROR.dat`.



\## Technologies

\- COBOL

\- GnuCOBOL 3.2.0

\- Visual Studio Code

\- Windows 10



\## Project Structure

\- `src/` - COBOL source code

\- `input/` - Input data

\- `output/` - Generated output files

\- `test-data/` - Expected output files

\- `build/` - Compiled executable



\## Compile on Windows



Initialize the GnuCOBOL environment:



```cmd

call C:\\Users\\lenovo\\Downloads\\GnuCOBOL\\set\_env.cmd

```



Compile the program:



```cmd

cobc -x -o build\\FILECONV.exe src\\FILECONV.cbl

```



\## Run on Windows



```cmd

build\\FILECONV.exe

```



\## Testing

\- 29 valid records processed.

\- 3 invalid records processed.

\- Generated sorted output matched the supplied expected output.

\- Generated error output matched the supplied expected output.



\## Compatibility

Tested successfully with GnuCOBOL 3.2.0 on Windows 10.
