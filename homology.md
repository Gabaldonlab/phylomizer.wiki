# Homology Search
- - -

### Supported packages.

+   [**BLAST+**](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/) +info: [User's manual] [blast_manual]

+   [**HMMER**](http://hmmer.janelia.org/) +info: [User's manual] [hmmer_manual]

+   [**Legacy BLAST**](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/release/LATEST/)
- - -

[blast_manual]: http://www.ncbi.nlm.nih.gov/books/NBK1762/
[hmmer_manual]: ftp://selab.janelia.org/pub/software/hmmer3/3.1b1/Userguide.pdf

### Configuration file description - default configuration

    ## HOMOLOGY SEARCH Step. General parameters, available modes and programs are
    ## defined here

    ## General parameters
    e_value             parameter      1e-5
    coverage            parameter      0.5

    ## you can set 'no_limit' for avoiding selecting any specific number of hits
    ## during the search
    hits                parameter      150

    ## Protein Homology search

    homology            mode           legacy_blast

    ## Legacy NCBI BLAST
    legacy_blast        mode           blastpgp
    blastpgp            binary
    blastpgp_params     parameter      -FT -b 5000 -a 2 -m8 -s -z 1000000 -t0

    ## NCBI BLAST+
    blast+              mode           psiblast
    psiblast            binary
    psiblast_params     parameter      -seg yes -num_alignments 5000 -num_threads 2
    psiblast_params     parameter      -outfmt 6 -use_sw_tback -dbsize 1000000
    psiblast_params     parameter      -comp_based_stats 0

    ## HMMER Search based on a single query sequence rather than an alignment
    phmmer              binary

    ## jackhmmer is an iterative search akin to PSI-BLAST
    jackhmmer           binary

    ## It's also possible to perform the homology search using an input
    ## alignment for HMMSearch
    hmmbuild            binary
    hmmsearch           binary

    ## HMMER parameters
    hmmer_params        parameter      --noali --nobias --nonull2 --cpu 2 -Z 1000000

### Notes

*    Which are the default parameters?

*    How **HMMER** results are filtered out?

*    How **BLAST** results are filtered out?
