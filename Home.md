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

### Generating mutant sequences
IF you want to generate single mutations of a set of sequences, you can use the script:
```
python ~/JunctionLibrary/mutate_seqs.py -h
  -h, --help            show this help message and exit
  -s SEQS, --seqs SEQS  sequences (i.e. side1 and side2) to mutate.
  -p POSITIONS, --positions POSITIONS
                        positions to mutate. should be a string, ; separated
                        for two sides, comma separated for positions
  -out OUT_FILE, --out_file OUT_FILE
                        file to save output
```
This may be useful for generating all single mutants of a tertiary contact. You can also choose a subset of positions to mutate, i.e. -p "1,2,3;5" will mutate positions 1, 2, and 3 on side1 and position 5 on side2 (IMPORTANT: these are 0-indexed as is standard for python) (Also important: the semicolon and commas may mean you need this argument in double quotes).
 
### Generating helix sequences
If you want to generate a set of helix sequences based on a set of junction sequences and a 'base' sequence with different lengths/positions within the helix, you can use the script:
```
python ~/JunctionLibrary/make_helix_seqs.py -h
  -h, --help            show this help message and exit
  -c HELIX_CONTEXT, --helix_context HELIX_CONTEXT
                        side1 of helix
  -m MODE, --mode MODE  mode in which to insert junctions. Can be "along" =
                        all possible locations in 8, 9, 10, 11 bp helices, or
                        "standard" = one length in 8, 11, and three lengths in
                        9 and 10 bp
  -l LENGTHS [LENGTHS ...], --lengths LENGTHS [LENGTHS ...]
  -o OFFSETS [OFFSETS ...], --offsets OFFSETS [OFFSETS ...]
  -r JUNCTION_SEQS, --junction_seqs JUNCTION_SEQS
                        side1 and side2 of the junction sequence
  -f FLANK_TO_ADD, --flank_to_add FLANK_TO_ADD
                        bases to add above and below junction seq.
                        default="U_U"
  -out OUT_FILE, --out_file OUT_FILE
                        file to save output
```
This script allows you to use one of the default options on where to incorporate the junction ('along'), but you can also define. For example:
```
python ~/JunctionLibrary/make_helix_seqs.py -c seq_params/helix_seqs.dat -r seq_params/junction_seqs_TAR.dat -l 10 -o 0
```
will put the junctions in 'junction_seqs_TAR.dat' into the center position of the length 10 sequence of each of the contexts given in 'seq_params/helix_seqs.dat'.

If run as:
```
python ~/JunctionLibrary/make_helix_seqs.py -c seq_params/helix_seqs.dat -r seq_params/junction_seqs_TAR.dat -l 9,10,10,11 -o 0,-1,1,0
```
will put the junctions in the center position of length 9 bp helix and the length 11 bp helix, as well as two positions in the length 10 helix.

On the other hand:
```
python ~/JunctionLibrary/make_helix_seqs.py -c seq_params/helix_seqs.dat -r seq_params/junction_seqs_TAR.dat -m along
```
will put the junctions in all possible positions in the length 8, 9, 10, and 11 bp helices.