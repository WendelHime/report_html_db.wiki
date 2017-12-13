Clients package represents a communication layer between any application and a REST endpoint to a Service application. There is two clients available:
* [BlastClient](#blastclient)
* [SearchDBClient](#searchdbclient)

# BlastClient
This class provide functions that allows a communication with the Service application, standarzing requests of BLAST functions

| Property | Description |
| :-- | :-- |
| rest_endpoint | REST endpoint URL |

## Methods
### stringifyParameters($parameters)
Receives a hash reference and stringify them to return like parameters URL<br />
Return a string with URL parameters

### makeRequest($rest_endpoint, $action, $parameters, $method)
Create a request<br />
Return content response

| Parameters | Description |
| :-- | :-- |
| rest_endpoint | REST endpoint to Service application |
| action        | Action to be executed |
| parameters    | A hash reference of parameters to be stringified |
| method        | Method to execute request(POST, GET) |

### search($self, $parameters)
Execute a request of BLAST search in Service application<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse<br />
The next table, it's a demonstration of key values to parameters

| Key | Value |
| :-- | :-- |
| PROGRAM | Program name (blastn, blastp, blastx, tblastn, tblastx) |
| DATALIB | Data lib(PMN_genome_1 for all genes - nucleotidic  sequences, PMN_genes_1 for contigs in nucleotidic sequence, PMN_prot_1 for protein sequences) |
| QUERY_FROM | Set subsequence from |
| QUERY_TO | Set subsequence to |
| FILTER | Set filters(for low complexity use "L" value) |
| EXPECT | [Read more here](http://puma.icb.usp.br/blast/docs/newoptions.html#expect) |
| MAT_PARAM | [Read more here](http://puma.icb.usp.br/blast/docs/matrix_info.html) |
| UNGAPPED_ALIGNMENT | "is_set" if you want a ungapped alignment |
| GENETIC_CODE | [Read more here](http://puma.icb.usp.br/blast/docs/newoptions.html#gencodes) |
| DB_GENETIC_CODE | [Read more here](http://puma.icb.usp.br/blast/docs/newoptions.html#gencodes) |
| COST_OPEN_GAP | [Read more here](http://puma.icb.usp.br/blast/docs/matrix_info.html) |
| COST_EXTEND_GAP | [Read more here](http://puma.icb.usp.br/blast/docs/matrix_info.html) |
| WORD_SIZE | Word size for wordfinder algorithm (length of best perfect match) |
| ALIGNMENT_VIEW | [Read more here](http://puma.icb.usp.br/blast/docs/options.html#alignmentviews) |
| DESCRIPTIONS | [Read more here](http://puma.icb.usp.br/blast/docs/newoptions.html#descriptions) |
| ALIGNMENTS | [Read more here](http://puma.icb.usp.br/blast/docs/newoptions.html#alignments) |

### fancy($self, $blast)
Create a request to Service application asking to run fancy_blast.pl with BLAST result
Returns a Report_HTML_DB::Models::Services::BaseResponse

| Parameters | Description |
| :-- | :-- |
| blast | blast result as a string |

# SearchDBClient
This class provide functions that allows a communication with the Service application, standarzing requests for search database actions

| Property | Description |
| :-- | :-- |
| rest_endpoint | REST endpoint URL |

## Methods
### stringifyParameters($parameters)
Receives a hash reference and stringify them to return like parameters URL<br />
Return a string with URL parameters

### makeRequest($rest_endpoint, $action, $parameters, $method)
Create a request<br />
Return content response

| Parameters | Description |
| :-- | :-- |
| rest_endpoint | REST endpoint to Service application |
| action        | Action to be executed |
| parameters    | A hash reference of parameters to be stringified |
| method        | Method to execute request(POST, GET) |

### getPipeline($self)
Method used to get pipeline ID<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse with pipeline_id as response

### getRibosomalRNAs($self, $pipeline)
Method used to get ribosomal RNAs from database<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse with a list of [Report_HTML_DB::Models::Application::RBSSearch](/WendelHime/report_html_db/wiki/Models#report_html_dbmodelsapplicationrbssearch) response.

| Parameters | Description |
| :-- | :-- |
| pipeline | Pipeline ID |

### getrRNASearch($self, $parameters)
Method used to request a search for rRNA<br />
Returns a Report_HTML_DB::Models::Services::PagedResponse with array of feature IDs of rRNA results as response
The next table, illustrates keys and descriptions which compose the hash reference $parameters

| Key | Descriptions |
| :-- | :-- |
| pipeline | Pipeline ID |
| pageSize | Quantity of elements |
| offset   | Offset of search |
| type     | Type of rRNA |
| contig   | Contig ID |

### getFeatureID($self, $uniquename)
Method used to request feature ID by uniquename<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse with feature ID as response

| Parameters | Description |
| :-- | :-- |
| uniquename | Uniquename from feature |

### getGene($self, $pipeline, $geneID, $geneDescription, $noDescription, $individually, $featureId, $pageSize,      $offset, $contig)
Method used to get Genes<br />
Returns a Report_HTML_DB::Models::Services::PagedResponse with a list of [Report_HTML_DB::Models::Application::Feature](/WendelHime/report_html_db/wiki/Models#report_html_dbmodelsapplicationfeature) as response

| Parameters | Description |
| :-- | :-- |
| pipeline | Pipeline ID |
| geneID | Search by genes with this locus tag |
| geneDescription | Search by genes with this description |
| noDescription | Search by genes which don't contain this description |
| individually | Match all terms, positive values can be "on", 1; set 0 if you don't want |
| featureId | Search by a list of genes with those feature ID; Should be a string with feature IDs separated by spaces |
| pageSize | Quantity of elements |
| offset   | Offset of search |

### getGeneBasics($self, $id, $pipeline)
Method used to return basic data of genes from database: the beginning position from sequence, final position from the sequence, type, name<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse with a list of [Report_HTML_DB::Models::Application::Feature](/WendelHime/report_html_db/wiki/Models#report_html_dbmodelsapplicationfeature) as response. 

| Parameters | Description |
| :-- | :-- |
| id | Feature ID |
| pipeline | Pipeline ID |


### getSubsequence($self, $type, $contig, $sequenceName, $start, $end, $pipeline)
Method used to get subsequence stretch of gene<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse with a subsequence string as response

| Parameters | Description |
| :-- | :-- |
| type | Type of sequence (CDS, or anything else) |
| contig | Contig's name, if you're using a type of sequence different of "CDS", contig's name is required |
| sequenceName | Sequence's name, if you're using a type of sequence equal "CDS", sequence's name is required |
| start | Start position |
| end | End position |
| pipeline | Pipeline ID |

### getSubevidences($self, $feature, $pipeline)
Method used to get subevidences by feature ID and pipeline ID<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse with a list of [Report_HTML_DB::Models::Application::Subevidence](/WendelHime/report_html_db/wiki/Models#report_html_dbmodelsapplicationsubevidence) as response

| Parameters | Description |
| :-- | :-- |
| feature | Feature ID |
| pipeline | Pipeline ID |

### getAnalysesCDS($self, $parameters)
Method used to realize search of analyses of protein-coding genes<br />
Returns a Report_HTML_DB::Models::Services::PagedResponse with a list of feature IDs as response<br />
The following table list key-value hash table parameters:

| Key | Description |
| :-- | :-- |
| pipeline | Scalar variable with pipeline ID |
| contig | Scalar variable with feature ID from contig |
| geneDesc | Scalar variable which realize search by all CDS with this description |
| noDesc | Scalar variable which realize search by all CDS that doesn’t have this description |
| individually | Scalar variable which make all terms from geneDesc and noDesc match  |
| noGO | Scalar variable, if you don’t want to have results related to GO annotation |
| goID | Scalar variable with GO Identifier  |
| goDesc | Scalar variable with GO Description  |
| noTC | Scalar variable, if you don’t want to have results related to TCDB annotation  |
| tcdbID | Scalar variable with TCDB ID  |
| tcdbFam | Scalar variable with TCDB Family |
| tcdbSubclass | Scalar variable with TCDB subclass  |
| tcdbClass | Scalar variable with TCDB class  |
| tcdbDesc | Scalar variable with TCDB description  |
| noBlast | Scalar variable, if you don’t want to have results related to BLAST annotations  |
| blastID | Scalar variable with BLAST identifier  |
| blastDesc | Scalar variable with BLAST description  |
| noRps | Scalar variable, if you don’t want to have results related to RPS-BLAST annotations  |
| rpsID | Scalar variable with RPS-BLAST Identifier  |
| rpsDesc | Scalar variable with RPS-BLAST Description  |
| noKEGG | Scalar variable, if you don’t want to have results related to KEGG annotations  |
| koID | Scalar variable with KEGG Identifier  |
| keggPath | Scalar variable with KEGG Pathway |
| keggDesc | Scalar variable with KEGG description  |
| noOrth | Scalar variable, if you don’t want to see results related to orthology annotations.  |
| orthID | Scalar variable with orthology Identifier  |
| orthDesc | Scalar variable with orthology description  |
| noIP | Scalar variable, if you don’t want to see results related to InterProScan annotations.  |
| interproID | Scalar variable with InterProScan identifier  |
| interproDesc | Scalar variable with InterProScan description  |
| noTMHMM | Scalar variable, if you don’t want results related to TMHMM annotations.  |
| TMHMMdom | Scalar variable with number of transmembrane domains  |
| tmhmmQuant | Scalar variable which auxiliate search of TMHMMdom, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |
| noDGPI | Scalar variable, if you don’t want results related to DGPI annotations.  |
| cleavageSiteDGPI | Scalar variable with cleavage site from DGPI  |
| scoreDGPI | Scalar variable with score from DGPI  |
| cleavageQuant | Scalar variable which auxiliate search of cleavageSiteDGPI, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| scoreQuant | Scalar variable which auxiliate search of scoreDGPI, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| noPreDGPI | Scalar variable, if you don’t want results related to PreDGPI annotations.  |
| namePreDGPI | Scalar variable with name of PreDGPI  |
| positionPreDGPI | Scalar variable with position from PreDGPI  |
| positionQuantPreDGPI | Scalar variable which auxiliate search of positionPreDGPI, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| specificityPreDGPI | Scalar variable specifity from PreDGPI  |
| specificityQuantPreDGPI | Scalar variable which auxiliate search of specificityPreDGPI, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| sequencePreDGPI | Scalar variable with sequence to compare with PreDGPI annotations  |
| noBigGPI | Scalar variable, if you don’t want results related to BiGPI annotations.  |
| pvalueBigpi | Scalar variable value from BiGPI  |
| pvalueQuantBigpi | Scalar variable which auxiliate search of quantity BiGPI, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| positionBigpi | Scalar variable value with the position of BiGPI annotation  |
| positionQuantBigpi | Scalar variable which auxiliate search of position BiGPI, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| noPhobius | Scalar variable, if you don’t want results related to Phobius annotations.  |
| TMdom | Scalar vairable, quantity of transmembrane domains  |
| tmQuant | Scalar variable which auxiliate search of parameter TMdom, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| sigP | Scalar variable if you want the phobius with result with signal peptide. If you don’t care: “sigPwhatever”, if you want: “sigPyes”, if you don’t want: “sigPno”  |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |

### getTRNA($self, $parameters)
Method used to get a list of tRNA annotated<br />
Return a Report_HTML_DB::Models::Services::PagedResponse with a list of Report_HTML_DB::Models::Application::TRNASearch as response <br />
The following table list key-value hash table parameters:

| Key | Description |
| :-- | :-- |
| pipeline | Scalar variable with pipeline ID |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |
| contig | Scalar variable with feature ID from contig |
| tRNAaa | Scalar variable to search tRNA by amino acid |
| tRNAcd | Scalar variable to search tRNA by codon |

### getTandemRepeats($self, $parameters)
Method used to get a list of tandem repeats annotated by annotation_trf.pl<br />
Return a Report_HTML_DB::Models::Services::PagedResponse with a list of Report_HTML_DB::Models::Application::TRFSearch as response<br />
The following table list key-value hash table parameters:

| Key | Description |
| :-- | :-- |
| pipeline | Scalar variable with pipeline ID |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |
| contig | Scalar variable with feature ID from contig |
| TRFrepSeq | Scalar variable with sequence in repetition unit |
| TRFrepSize | Scalar variable with repetition units of bases |
| TRFsize | Scalar variable which auxiliate search of repetition units of bases, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |
| TRFrepNumMin | Scalar variable with occurrences in this min value |
| TRFrepNumMax | Scalar variable with occurrences in this max value |

### getncRNA($self, $parameters)
Execute a GET request, asking for non coding RNAs<br />
Return a Report_HTML_DB::Models::Services::PagedResponse with a list of Report_HTML_DB::Models::Application::NcRNASearch as response </br>
The next table, illustrates keys and descriptions which compose the hash reference $parameters

| Key | Description |
| :-- | :-- |
| pipeline | Scalar variable with pipeline ID |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |
| contig | Scalar variable with feature ID from contig |
| ncRNAtargetID | Scalar variable with target ID from RFAM |
| ncRNAevalue | Scalar variable with evalue from result |
| ncRNAevM | Scalar variable which auxiliate search with evalue result, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none"  |
| ncRNAtargetName | Scalar variable with target name |
| ncRNAtargetClass | Scalar variable with target class |
| ncRNAtargetType | Scalar variable with target type |
| ncRNAtargetDesc | Scalar variable with target description |

### getTranscriptionalTerminator($self, $parameters)
Execute a GET request, asking by transcriptional terminators annotations<br />
Return a Report_HTML_DB::Models::Services::PagedResponse with Report_HTML_DB::Models::Application::TranscriptionalTerminator as response<br />
The next table, illustrates keys and descriptions which compose the hash reference $parameters

| Key | Description |
| :-- | :-- |
| pipeline | Scalar variable with pipeline ID |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |
| contig | Scalar variable with feature ID from contig |
| TTconf | Scalar variable with transcriptional termintators with confidence score |
| TTconfM | Scalar variable which auxiliate search with confidence score result, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |
| TThp | Scalar variable with transcriptional terminators with hairpin score |
| TThpM | Scalar variable which auxiliate search with hairpin score result, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |
| TTtail | Scalar variable with transcriptional terminators with tail score |
| TTtailM | Scalar variable which auxiliate search with tail score result, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |

### getRBSSearch($self, $parameters)
Execute a GET request, asking by ribosomal binding sites annotation<br />
Return a Report_HTML_DB::Models::Services::PagedResponse with a list of Report_HTML_DB::Models::Application::RBSSearch as response.<br />
The next table, illustrates keys and descriptions which compose the hash reference $parameters

| Key | Description |
| :-- | :-- |
| pipeline | Scalar variable with pipeline ID |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |
| contig | Scalar variable with feature ID from contig |
| RBSpattern | Scalar variable with a sequence pattern |
| RBSshift | Scalar variable with "on" for true value or 0 for false, represents a search for all ribosomal binding site predictions that recommend a shift in start codon position |
| RBSshiftM | Scalar variable with option values, if you want upstream, value should be "neg"; if you want downstream, value should be "pos"; if you want either, value should be "both"
| RBSnewcodon | Scalar variable with "on" for true value or 0 for false, represents a search for all ribosomal binding site predictions that recommend a change of start codon |

### getAlienHunter($self, $parameters)
Execute a GET request, asking by horizontal transferences annotations<br />
Return a Report_HTML_DB::Models::Services::PagedResponse with a list of Report_HTML_DB::Models::Application::AlienHunterSearch as response<br />
The next table, illustrates keys and descriptions which compose the hash reference $parameters

| Key | Description |
| :-- | :-- |
| pipeline | Scalar variable with pipeline ID |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |
| contig | Scalar variable with feature ID from contig |
| AHlen | Scalar variable with length of regions predicted |
| AHlenM | Scalar variable which auxiliate search with length of regions predicted result, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |
| AHscore | Scalar variable with value to get regions of score |
| AHscM | Scalar variable which auxiliate search with regions of score result, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |
| AHthr | Scalar variable with value to get regions of threshold |
| AHthrM | Scalar variable which auxiliate search with regions of treshold result, if you want exatly value: “exact”, less: “orLess”, more: “orMore”, or none: "none" |

### getGeneByPosition($self, $start, $end, $contig, $pipeline, $pageSize, $offset)
Execute a GET request, asking for genes by position
Return a Report_HTML_DB::Models::Services::PagedResponse with a list of Report_HTML_DB::Models::Application::Feature as response

| Parameters | Description |
| :-- | :-- |
| start | Start position |
| end | End position |
| pipeline | Scalar variable with pipeline ID |
| pageSize | Scalar variable with the page size |
| offset | Scalar variable with the offset |
| contig | Scalar variable with feature ID from contig |

### getTargetClass($self, $pipeline_id)
Execute a GET request, asking by target classes in database<br />
Return a Report_HTML_DB::Models::Services::BaseResponse with a list of target classes as response

| Parameters | Description |
| :-- | :-- |
| pipeline_id | Pipeline ID |

### getSimilarityEvidenceProperties($self, $feature_id)
Execute a GET request, asking by similarity evidence properties from a evidence
Return a Report_HTML_DB::Models::Services::BaseResponse with a hash of properties as response

| Parameters | Description |
| :-- | :-- |
| feature_id | Feature ID from evidence |

### getIdentifierAndDescriptionSimilarity($self, $feature_id)
Execute a GET request, asking by identifier and description from a similarity evidence
Return a Report_HTML_DB::Models::Services::BaseResponse with a hash composed by identifier and description properties, as response

| Parameters | Description |
| :-- | :-- |
| feature_id | Feature ID from evidence |

### getIntervalEvidenceProperties($self, $feature, $typeFeature, $pipeline)
Execute a GET request, asking by interval evidence properties from a evidence
Return a Report_HTML_DB::Models::Services::BaseResponse with a list of hashs composed by key and values as a response

| Parameters | Description |
| :-- | :-- |
| feature | Feature ID from evidence |
| typeFeature | Component name |
| pipeline | Pipeline ID |

### getGOResultsByFeatureID($self, $pipeline_id, $feature_id)
Execute a GET request, asking by GO results based on feature ID
Return a Report_HTML_DB::Models::Services::BaseResponse with a list of GO results as response

| Parameters | Description |
| :-- | :-- |
| pipeline_id | Pipeline ID |
| feature_id | Feature ID |
