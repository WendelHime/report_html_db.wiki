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
The next table, illustrates keys and descriptions that compose the hash reference $parameters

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
Method used to realize search of analyses of protein-coding genes
Returns a Report_HTML_DB::Models::Services::PagedResponse with a list of feature IDs as response

| Parameters | Description |
| :-- | :-- |
| | |
| | |
| | |