# TE_movement
Scripts and tools for finding high-confidence transposable element transposition events between closely related genomes


1. **Genome annotation with EDTA**
  - To document
2. **Conversion of EDTA annotations to panREPET input annotations**
  - To document
3. **Running panREPET to identify Shared/Unique TEs from flanking sequences**
  - To document
4. **Running sourmash pipeline to compare internal sequences of TEs**
- To document
5. **Identifying potential TE transposition events with Python**
  - A transposition will be indicated by one TE sharing high identity with another TE in the genome, but being marked as Unique in both (i.e. they have different flanking sequences!)
6. **Further filtering of these potential transpositions**
- Many may appear as "transpositions", but are really two TEs at near identical coordinates which failed to be marked as shared.
  - For example, their flanking sequences may have diverged rapidly (e.g. from another TE moving adjacent to the TE in question)
- To document
