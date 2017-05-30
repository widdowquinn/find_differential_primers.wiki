## Why emulate PrimerSearch?

The `PrimerSearch` step in the `diagnostic_primers` pipeline is very lengthy. To resolve this, we will be try to emulate the `PrimerSearch` steps using `Bowtie2`. 

## PrimerSearch and Bowtie2 comparisons

`PrimerSearch` reads in primer pairs from an input file and searches them against DNA sequence(s) specified by the user.

`Bowtie2` aligns sequencing reads to long reference sequences.

### PrimerSearch notes

`PrimerSearch` will only report "matches" if both primers in the pair have a match in opposite orientations.
-- we will need to address this in `Bowtie2` to try and get similar/the same results.

Each primer pair in `PrimerSearch` has a name, and 2 sequences (PrimerA and PrimerB). If PrimerA is aligned to the forward strand, PrimerB is then aligned to the reverse strand. The process is also reversed (PrimerB with the forward strand follwed by PrimerA with the forward strand) to get **all possible amplified regions**.

    #This is my primer file (name, PrimerA, PrimerB)
    D1S243  cacacaggctcacatgcc      gctccagcgtcatggact
    D1S468 aattaaccgttttggtcct     gcgacacacacttccc 
    D1S2845 ccaaagggtgcttctc        gtggcattccaacctc
    D1S1608 gatggcttttggggactatt    cactgagccaagtgacacag
    D1S2893 aaaacatcaactctcccctg    ctcaaaccccaataagcctt
    D1S2660 cacacatgcacatgcac       agtgacaccagcaggg

## Adjustments to Bowtie2

As Primersearch requires 2 primers (PrimerA and PrimerB), Bowtie2 will require 2 "primers". One way to address this is to align one "primer" sequence in bowtie2 to the genome, count 50-100bp (whatever the desired length) then take note of the desired reverse sequence to construct "PrimerB" resulting in a primer set.