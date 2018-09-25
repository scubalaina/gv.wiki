Downloading sequences from accession table

`1_download_ftp.py list_of_sequences.txt downloads`

Extracting proteins file from downloads

`find downloads/ -type f -name \*.protein.faa.gz | xargs cp -t proteins_folder/`

Running HMM with RNA pol genes using COG database

`python pmg_phylogeny.py -n -f -c gv_cogs.output -o gv_rnap_faa.output -d RNAP.full -i giant_virus_proteins`

Making tree

`ete3 build -a gv_rnap_faa.output --cogs gv_cogs.output -C 8 -o gv_tree_build_output -w standard_trimmed_fasttree -m sptree_fasttree_all`

Trimming and re-building tree

Use `.fa` file from ete3 output

`trimal -in tree.fa -out trimmed_tree.fa -automated1`

`fasttree -trimmed_tree.faa > trimmed_tree.nw`