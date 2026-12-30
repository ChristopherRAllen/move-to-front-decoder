# Move-To-Front Encoder and Decoder

A Python tool that encodes text files with move-to-front (MTF) coding and decodes
them back. Built for SENG 265 (Software Development Methods) at the University of
Victoria, Summer 2025.

## How it works
The program keeps a list of the words it has seen. A repeated word is written as
its position in the list, then moved to the front. Words used often stay near the
front and get small codes. Codes take 1 to 3 bytes, depending on the position.

## Run it
    python3 encode.py file.txt    # creates file_NEW.mtf
    python3 decode.py file.mtf    # creates file_NEW.txt

## Test it
    bash test-decode.sh
    bash test-encode.sh

The scripts compare the program's output with the expected files in `tests/`,
which come from the course. The decoder accepts both versions of the file format,
and the encoder writes the newer one.
