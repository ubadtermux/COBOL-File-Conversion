# COBOL File Conversion

## Project Description
A COBOL program that converts unsorted client records into sorted output records.

## Features
- Reads client records from a sequential input file.
- Validates county names using a predefined table.
- Separates valid and invalid records.
- Rearranges client names with surname first.
- Sorts records by county number and client name.
- Writes valid records to SCLIENTS.dat.
- Writes invalid records to ERROR.dat.

## Technologies
- COBOL
- GnuCOBOL 3.2.0
- Visual Studio Code
- macOS

## Project Structure
- src/ - COBOL source code
- input/ - Input data
- output/ - Generated output files
- test-data/ - Expected output files

## Compile
cobc -x -free -Wall -o build/FILECONV src/FILECONV.cbl

## Run
./build/FILECONV

## Testing
- 29 valid records processed.
- 3 invalid records processed.
- Both output files matched the supplied expected sample files.

