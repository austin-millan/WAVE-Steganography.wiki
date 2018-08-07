## Algorithms Used for Extracting

#### Text in WAV File

```
1. Read in the 16-bit "stegofile" (WAV audio file with embedded text file).
2. Extract the text file using LSB technique, retrieving the file's bits from the data section of the WAV file:
  2a. Iterate over the first 32 samples to extract the length of the embedded text file. 
  2b. For the remaining samples that contain bits of the embedded text, retrieve and save them, eventually pushing 8-bit arrays as bytes into a vector data structure.
  2c. Save.
Done.
```

#### Image in Audio

```
1. Read in the 16-bit "stegofile" (WAV audio file with embedded text file).
2. Decrypt the image using a modified Henon map formula.
  2a. Generate a series of values using the henon map formulas for every row in the image.
  2b. Looping over the pixels of the image, perform bitwise XOR-op on the R, G, and B channels
3. Extract the text file using LSB technique, retrieving the file's bits from the data section of the WAV file:
  3a. Iterate over the first 32 samples to extract the length of the embedded text file. 
  3b. For the remaining samples that contain bits of the embedded text, retrieve and save them, eventually pushing 8-bit arrays as bytes into a vector data structure.
  3c. Save.
Done.
```
