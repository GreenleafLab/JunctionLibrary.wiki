Welcome to the JunctionLibrary wiki!

This library is a set of script useful for making tectoRNA libraries.

A tectoRNA is a heterodimer that is often defined in terms of its different modular segments. Each member of the simplest class of tectoRNAs has a loop, helix, receptor, and base helix below the receptor. In an RNAMaP experiment, the tectoRNA piece may also be ordered with 'adapters', or common sequences that allow PCR and thus library assembly.

To assemble a set of tectoRNA chip pieces, you can use the following code:
```
python ~/JunctionLibrary/assemble_tecto_seqs.py -l seq_params/loop_1.dat -a seq_params/adapters_1.dat -b seq_params/base_1.dat -r seq_params/receptors_invitro_12.dat -s seq_params/helix_sides_50.w_info.csv -out test
```
where:
```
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
