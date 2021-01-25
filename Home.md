Welcome to the GEnView tutorial!

In this example, we'll walk you through the process of visualizing a genes genetic environment in several genomes using the GEnView pipeline.

**STEP 1**
***


The target genes are coding for the PER-1 family beta-lactamases. The first command would thus be:

`python /path/to/genview/genview_create_db.py -d /path/to/output_directory -db /path/to/input/PER.fna -p 10 -id 80 -scov 80 --acc_list /path/to/accessions/accession_list.csv -split 5 --assemblies
`

`PER.fna` is a fasta or multifasta file, containing the **amino acid sequence** of the protein to investigate, such as:


\>PER-1  
MNVIIKAVVTASTLLMVSFSSFETSAQSPLLKEQIESIVIGKKATVGVAVWGPDDLEPLLINPFEKFPMQSVFKLHLAMLVLHQVDQGKLDLNQTVIVNRAKVLQNTWAPIMKAYQGDEFSVPVQQLLQYSVSHSDNVACDLLFELVGGPAALHDYIQSMGIKETAVVANEAQMHADDQVQYQNWTSMKGAAEILKKFEQKTQLSETSQALLWKWMVETTTGPERLKGLLPAGTVVAHKTGTSGIKAGKTAATNDLGIILLPDGRPLLVAVFVKDSAESSRTNEAIIAQVAQTAYQFELKKLSALSPN


The header line for each protein sequence should be as simple as possible, and not contain '|'. As gene sequences will be extracted from the database by name, the amino acid sequences of translated genes you want to visualize together should have similar names, for example: Different variants of PER-type beta-lactamases are named PER-1, PER-2 and PER-6, and extracted from the database later using the common name PER.

`/path/to/accessions/accession_list.csv` is a file containing the genbank accessions of the assemblies/plasmids you want to search, one accession per line. Example:

GCA_000217935.2  
GCA_003990335.1  
GCA_001275035.1  
GCA_000986865.1  
GCF_003862465.1  
GCA_004005375.1  
GCA_008017875.1  

the `--assemblies` option specifies that these are assemblies stored at the NCBI Assembly Database, not plasmids. If you want to include plasmids from the NCBI Nucleotide database, specify `--plasmids` as well.

***
**STEP 2**

***

Now we extract the protein coding genes and their genetic environments from the genomes where the target gene of the translated protein was identified with an 80% identity threshold:

`python /path/to/genview/genview_extract.py -genes 'per' -o /path/to/output/directory/ -db /path/to/database/context_db_flank.db -id 80`

the path to context_db_flank.db is the path to the output of `genview_create_db.py`

This will create a directory named per_80_analysis in the specified output folder, containing a multifasta file with the extracted genes and their genetic environments.

***
**STEP 3**

***
The final step is the phylogeny based visualization of the sequences:

`python /path/to/genview/genview_visualize.py -db /path/to/database/context_db_flank.db -o /path/to/genview_extract_output/per_80_analysis/
`

This will generate the output files described in the README.txt on the main page, e.g a visualization of the sequences and metadata on the genes and their genetic environments.
