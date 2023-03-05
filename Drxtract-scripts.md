# Drxtract is compossed of the following scripts

## Drxtract
Main script that just run the others scripts to extract the data from the Macromedia Director file.

## Riffxtract
This script extracts the contents of a RIFF file.

**Usage:**
```
riffxtract [pc|mac] <file.drx> <directory>
```

* pc/mac: The type of Director file (for Mac or for PC).
* file.drx: The path to the Director file to extract (or any RIFF file).
* directory: The name of the directory where the contents will be extracted to.

The files will actually be extracted inside <directory>/bin.

## Vwlbxtract
This script extracts the labels of the Director score from the VWLB file.

**Usage:**
```
vwlbxtract <directory>
```

* directory: The directory where the contents have been extracted by Riffxtract.

This script will look for a file with VWLB extension inside <directory>/bin and it will create the <directory>/markers.json file with the scoreboards markers.

## Vwlbxtract
This script extracts the labels of the Director score from the VWLB file.

**Usage:**
```
vwlbxtract <directory>
```

* directory: The directory where the contents have been extracted by Riffxtract.

This script will look for a file with VWLB extension inside <directory>/bin and it will create the <directory>/markers.json file with the scoreboards markers.

## Fmapxtract
This script extracts the font map information from the Fmap file.

**Usage:**
```
fmapxtract <directory>
```

* directory: The directory where the contents have been extracted by Riffxtract.

This script will look for a file with Fmap extension inside <directory>/bin and it will create the <directory>/fonts.json file with the fonts map information.

## Casxtract
This script extracts the casting information from various files.

**Usage:**
```
casxtract [pc|mac] <directory>
```

* pc/mac: The type of Director file (for Mac or for PC).
* directory: The directory where the contents have been extracted by Riffxtract.

This script will extract the basic casting elements information from the following files:
* KEY_ file: it contains the relationship between the casting elements and the binary files that contains the casting elements data.
* CAS_ file: it contains the order of the casting elements.
* VWCF file: it contains the movie information. It is the source for the config.json file generation.
* CASt file: these files contains the general information of the casting elements. They are the source of the data.json files that will be generated.
