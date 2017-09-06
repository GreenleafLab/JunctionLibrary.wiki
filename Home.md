Welcome to the JunctionLibrary wiki!

This library is a set of script useful for making tectoRNA libraries.

A tectoRNA is a heterodimer that is often defined in terms of its different modular segments. Each member of the simplest class of tectoRNAs has a loop, helix, receptor, and base helix below the receptor. In an RNAMaP experiment, the tectoRNA piece may also be ordered with 'adapters', or common sequences that allow PCR and thus library assembly.

### Assembling many tectoRNA sequences 
To assemble a set of tectoRNA chip pieces, you can use the following script:
```
python ~/JunctionLibrary/assemble_tecto_seqs.py -h

  -h, --help            show this help message and exit
  -l LOOPS, --loops LOOPS
                        loop sequences
  -a ADAPTER_SEQS, --adapter_seqs ADAPTER_SEQS
                        side1 and side2 of the adapter sequences
  -b BASE_SEQS, --base_seqs BASE_SEQS
                        side1 and side2 of the base sequence helix of tectoRNA
  -r RECEPTOR_SEQS, --receptor_seqs RECEPTOR_SEQS
                        side1 and side2 of the receptor sequence
  -s HELIX_SEQS, --helix_seqs HELIX_SEQS
                        side1 and side2 of the helix sequences
  -out OUT_FILE, --out_file OUT_FILE
                        file to save output
```
Each of the sequence files (with the exception of the loop) has to have columns 'side1' and 'side2', each of which gives the sequence (5' to 3') of the segment 5' of the loop (side1) or 3' of the loop (side2). All other columns are assumed to be annotations. For example, the file:
```
side1	side2	r_name
UAUGG	CCUAAG	11ntR
UACGG	CCUACG	11ntR_5C_9C
UAUGG	CCUACG	11ntR_5C
CAUGG	CCUAAA	11ntR_6A_7C
CACGG	CCUAAA	11ntR_6A_7C_9C
UAUGG	CCUGUG	C7.10
GAUGG	CCUGUAC	C7.2
UAUGG	CCUGAAG	C7.9
GAGGG	CCCUAAC	IC3
GUAGG	CCUAAAC	VC2
```
gives the sequence of 10 distinct receptors, with distinct names (r_name). 

The 'loop' file has to have a column named 'seq', e.g.:
```
seq	loop_name
GGAA	GGAA
```

In the `assemble_tecto_seqs` script, all of the combinations of loop, helix, receptor, base, and adapters are saved in a final output file.


