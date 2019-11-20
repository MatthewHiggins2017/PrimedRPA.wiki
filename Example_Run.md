## Example Run.

In this example we are going to attempt to design RPA primer sets to detect the presence of the most common human infecting *Plasmodium* (*P.falciparum, P.malariae, P.knowlesi, P.vivax*) whilst minimising offsite binding to potential background sequences such as the human mitochondrion.

Estimated time to complete = **5 minutes**

## Walk Through.

**1)** Navigate into the PrimedRPA-master directory.

**2)** Navigate into the Example_Run sub-directory within the main PrimedRPA-master directory. Three files should be present in this sub-directory and can be identified using the ls command as shown below:

```
ls

# Output:
# Background_Human_Mito.fasta
# Example_Run_PrimedRPA_Parameters.txt		
# Plasmodium_Sequences.fasta

```

The input file *Plasmodium_Sequences.txt* contains 4 unaligned fasta sequences taken from NCBI. Whereas the background file, *Human_Mito.fasta* contains just a single sequences representing the human mitochondria.

**3)** Open the parameters file, *Example_Run_PrimedRPA_Parameters.txt* with your preferred text editor and double check each parameter to ensure they are all correct given the input / background files provided.


```
# Open the parameters file using nano:
nano Example_Run_PrimedRPA_Parameters.txt

# As the input file contains multiple unaligned
# sequences we need to change the parameter which
# defines the input files contents from SS to MS
# as shown below:

Please classify the contents of the input fasta file as one of the following options: [SS, MS, MAS]. Whereby:
 SS = Single sequence
 MS = Multiple unaligned sequences
 MAS = Multiple aligned sequences

>MS

```

**4)** Now all checks are complete we can attempt our first primer design run using the command below:

```
PrimedRPA Example_Run_PrimedRPA_Parameters.txt
```

As this is the first-time running analysis on the input and background sequences files provided
several one-off steps will occur:

* Clustalo will align the input file and output an aligned version. This file shall be named according to the input file but with the \_Aligned.fasta prefix appended, so in our case the *Plasmodium_Sequences_Aligned.fasta*
will be generated.

* On alignment completion, possible primer / probe binding sites will identified. If we are satisfied with all parameters prior to defining the Repeat Nucleotide Cut Off such as the primer length, amplicon length and required binding site homology, then we can save these binding sites by indicating **Yes** when the prompt outlined below arises:

![Command Prompt One](https://user-images.githubusercontent.com/34611056/69241800-73439e80-0b97-11ea-9fb3-ed95d64fc6e8.png)


The binding sites will be saved to the file *\<Run_ID\>PrimedRPA_Primer_Binding_Sites.csv* so in our case this will be
*Run_One_PrimedRPA_Primer_Binding_Sites.csv*.


* makeblastDB will be activated to generate a Blastn query database using the background sequence file provided. The corresponding database will be stored in the a directory named as  *Background\_\<Background Sequence Name\>\_Blastn_DB_PrimedRPA*. So in our case the directory *Background_Human_Mito_Blastn_DB_PrimedRPA* is created.


Sadly no primer sets passed our first design attempt. However from the generated output we can see that several primers failed on the last stage of filtering when assessing their ability to form secondary structures of dimerise.

**5)** To overcome this, we can relax the stringent secondary structure and dimerisation based filters by editing the
*Example_Run_PrimedRPA_Parameters.txt* file as follows:

```
Below please indicate the percentage match tolerance for primer-probe dimerisation:
>30

Below please indicate percentage match tolerance for primer / probe secondary structure formation:
>40
```

To note:

* As we are only adjusting downstream filtering stages and the input file remains unchanged we can utilise the previously saved binding sites from our prior run.

* To utilise these sites we have to leave the Run Reference parameter unchanged. This is the first parameter in the Example_Run_PrimedRPA_Parameters.txt file.


To initiate our second attempt at primer design run the command below:

```
PrimedRPA Example_Run_PrimedRPA_Parameters.txt
```

**6)** This time primer design should be successful, with three unique sets being identified. These primer sets will be written to the file *Run_One_PrimedRPA_Output.csv* whose contents should match those displayed in the table below:


Forward Primer | Reverse Primer | Maximum Background Binding Percentage
------------ | ------------- | -------------
TACTATTGGCACCTCCATGTCGTCTCATCGC | TTTCCGGCTGTTTCCATCTCAACTCTACAGG | 32.527
TACTATTGGCACCTCCATGTCGTCTCATCGC | CCTTTCCGGCTGTTTCCATCTCAACTCTACA | 32.527
TACTATTGGCACCTCCATGTCGTCTCATCGC | CTTTCCGGCTGTTTCCATCTCAACTCTACAG | 32.527
