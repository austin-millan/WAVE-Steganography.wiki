# Algorithms Used for Embedding

#### Text in WAV File
```
1. Read in the text and 16-bit cover WAV audio file.
2. Embed the text file using LSB technique, storing bits of the text file in the data section of the WAV file:
  2a. Store the length of the text file, storing the bits representing the (32-bit) file size within
the first 32 samples (16-bits per sample = 512 bits) of the WAV file.
within. 
  2b. Store the text file in the remaining samples of the WAV file.
  2c. Save.
Done.
```


#### Image in audio

```
1. Read in the image and 16-bit cover WAV audio file.
2. Encrypt the image using a modified Henon map formula.
  2a. Generate a series of values using the henon map formulas for every row in the image.
  2b. Looping over the pixels of the image, perform bitwise XOR-op on the R, G, and B channels
of the pixel, using Henon value generated in the previous step.
3. Embed the image file using LSB technique, storing bits of the image in the data section of the WAV file:
  3a. Store the length of the image file, storing the bits representing the (32-bit) file size within
the first 32 samples (16-bits per sample = 512 bits) of the WAV file.
within. 
  3b. Store the image file in the remaining samples of the WAV file.
  3c. Save.
Done.
```