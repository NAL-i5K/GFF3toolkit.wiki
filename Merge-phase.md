## Integration of computationally predicted and manually curated gene models into a non redundant official gene set

The merge relies on curator-supplied information in a mandatory ‘Replaced Models’ Apollo field that specifies which gene models from the computationally predicted gene set should be replaced by the manually curated model. 

We first separate the manually curated models into five groups: 
 
1. deletion – a model has the status noted as ‘Delete’
2. simple replacement – a model has a single replace tag
3. new addition – a model has replace tag noted as ‘NA’ 
4. split replacement – a model shares a replace tag with other models
5. merged replacement – a model has multiple replace tags

Second, gene models from the computationally predicted gene set are replaced by the manually curated model for each group, except for models in the ‘deletion’ group, which are removed. Model IDs are handled as follows: For simple replacement, the IDs are inherited from the replaced computationally predicted models. For other types of replacement, new unique IDs are assigned (see [How does the merge work?](https://github.com/NAL-i5K/I5KNAL_OGS/wiki/Merge-phase#how-does-the-merge-work-back)). However, if it is the first time to construct an OGS, the pipeline has one additional step to re-assign new unique IDs for all OGS models.

Once the merge phase is finished, an OGS is generated, which includes the following files: 

|File type|Description|
|:--------|:----------|
|.gff | A gff3 file of official gene set|
|.fa | Fasta files derived from the gff3 file and genome assembly including, <ul><li>trans.fa - transcripts of all types of RNAs</li><li>cds.fa - coding sequences of mRNA</li><li>pep.fa - peptide sequences</li></ul>|
|IDmapping.csv|ID mapping table between the merged and computationally predicted gene sets|
|statistics.csv|A file with statistics of the merging procedure|

### How does the merge work? ([back](https://github.com/NAL-i5K/I5KNAL_OGS/wiki/Merge-phase#integration-of-computationally-predicted-and-manually-curated-gene-models-into-a-non-redundant-official-gene-set))

In this pipeline, a GFF3 file is parsed into a structure composed of simple python dict and list. Within a list, every gene model uses a tree structure to store the relationships between parents and children. The figure below showed an example (LDEC000006) how it works on the gff file of computationally predicted gene models. 
![](https://raw.githubusercontent.com/NAL-i5K/I5KNAL_OGS/I5KNAL_OGS/wiki_pic/I5KNAL_gff-merge_part1.png)

The same structure is also applied on the gff file of manually curated gene models, but one more attribute, 'replace=', is added and required for manually curated gene models. This mandatory ‘Replaced Models’ field specifies which gene models from the computationally predicted gene set should be replaced by the manually curated models. Here we provide an example that a computationally predicted gene model (LDEC000006) is split into two models after manual curation (See the figure below), and thus both of the manually curated models has the replace tag, LDEC000006.
![](https://raw.githubusercontent.com/NAL-i5K/I5KNAL_OGS/I5KNAL_OGS/wiki_pic/I5KNAL_gff-merge_part2.png)

During the MERGE phase, the LDEC000006 is removed from the python list/dict of computationally predicted gene set, as well as the tree structure of LDEC000006. Then, the two manually curated models are added into the python list/dict, and assigned with new unique IDs because this is a split replacement. Again, model IDs are handled as follows: For simple replacement, the IDs are inherited from the replaced computationally predicted models. For other types of replacement, new unique IDs are assigned. ([back to the top](https://github.com/NAL-i5K/I5KNAL_OGS/wiki/Merge-phase#integration-of-computationally-predicted-and-manually-curated-gene-models-into-a-non-redundant-official-gene-set))
![](https://raw.githubusercontent.com/NAL-i5K/I5KNAL_OGS/I5KNAL_OGS/wiki_pic/I5KNAL_gff-merge_part3.png)