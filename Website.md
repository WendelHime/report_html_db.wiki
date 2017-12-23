Website project provides to user a friendly web interface to realize searchs in annotation database, make some similarities searches, see global analyses reports, provide access to sequences annotated and some informations about the sequence analyzed<br />

# SQLite Database

When `report_html_db.pl` is executed, it reads the configuration files (JSON file to) and creates a SQLite database called `database.db`, located in `Organism-Website/database.db` this database file, provides some texts and storage the location of the annotation files for application, so, if you want to change this data you can use the command:<br />

```zsh 
sqlite3 Organism-Website/database.db
```

<br />
When some page is loaded, before that, Website application access sqlite database and realize a search for texts about that page. More information about database.db gonna be provided yet.

# Controllers

There is some controllers which we need to explain:

* Blast
* Root
* SearchDatabase
* Site

## Root

This controller receives and process all request to main pages, it define pages that will be used and provide to them, data to be replaced from `database.db`. There is some functions which just exists here because aren't REST functions, it means, they are functions that provide access to download some data, access some pages that aren't processed.

### /GlobalAnalyses
Loads global analyses page
Don't have parameters
Don't return nothing

### /SearchDatabase
Loads search database page
Don't have parameters
Don't return nothing

### /About
Loads about page
Don't have parameters
Don't return nothing

### /Blast
Loads Blast page
Don't have parameters
Don't return nothing

### /Downloads
Loads Download page
Don't have parameters
Don't return nothing

### /Help
Loads help page
Don't have parameters
Don't return nothing

### /
Loads Home page
Don't have parameters
Don't return nothing

### /DownloadFile
This action allow the user to download a sequence file
Don't return nothing

| Parameters | Description |
| :-- | :-- |
| type | Tag to file to be downlaoded(<br />'ag' to download all genes, <br />'trg' to download tRNA sequences, <br />'rrg' to download rRNA squences, <br />'oncg' to download RNA sequences, <br />'pro' to download all nucleotidic sequences, <br />'ac' to download all contig sequences, <br />'tt' to download all transcriptional terminators sequence, <br />'ftb' to download feature table submission reports, <br />'eft' to download feature table artemis reports, <br />'gff' to download GFF3 reports) |


### /DownloadSequence
This action allow the user to download a stretch sequence<br /> 
Don't return nothing

| Parameters | Description |
| :-- | :-- |
| contig | Contig name |
| start | Start position |
| end | End position |
| reverseComplement | Do you want a reverse complement? |


## Site

This is a mixed REST and common controller which is composed by some functions executed by Javascript when website application is running and there is some request events to be executed and some functions that allow the user to download some files. All functions here should be executed with a GET requisition, if it's a REST request, should have in header a parameter `"content-type" = "application/json"`.



### /GetHTMLContent
Method used to get HTML content from file by filepath<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse which in response, there's the HTML content.

| Parameters | Description |
| :-- | :-- |
| filepath | Filepath to HTML required inside root directory |


### /Components
Method used to get all Components used in annotations<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse which in response, there's a components list. 
Don't receive any parameter

### /FileByComponentID
Method used to get file by component id<br /> 
Returns compressed file with all annotations from a gene

| Parameters | Description |
| :-- | :-- |
| id | Feature ID |

### /ViewResultByComponentID
Method used to view result by component ID<br /> 
Returns annotation result


| Parameters | Description |
| :-- | :-- |
| locus_tag| Feature ID |
| name | Component name |


### /ViewFileByContigAndType
Method used to view result by contig and type which type is a substring of a component name<br /> 
Returns annotation result

| Parameters | Description |
| :-- | :-- |
| type | Component name |
| contig  | Contig name |

### /DownloadFileByContigAndType
Method used to download file by contig and type<br /> 
Returns annotation result

| Parameters | Description |
| :-- | :-- |
| type | Component name |
| contig  | Contig name |


### /Contig
Method used to realize search by contigs, optional return a stretch or a reverse complement<br />
Returns a Report_HTML_DB::Models::Services::BaseResponse which in response, there's an object with Contig information. 

| Parameters | Description |
| :-- | :-- |
| contig | Contig ID |
| contigStart | Start position |
| contigEnd | End position |
| revCompContig | Do you want it reverse complemented? |

## Blast
This REST controller execute BLAST request service<br />

### /Blast/search
This function execute a service request to execute a BLAST search and fancy_blast.pl
Returns a Report_HTML_DB::Models::Services::BaseResponse which in response there is a image codified in Base64 and the HTML BLAST response.

| Parameters | Description |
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
