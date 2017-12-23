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
| type | Tag to file to be downlaoded(
'ag' to download all genes,
'trg' to download tRNA sequences,
'rrg' to download rRNA squences, 
'oncg' to download RNA sequences,
'pro' to download all nucleotidic sequences,
'ac' to download all contig sequences,
'tt' to download all transcriptional terminators sequence ,
'ftb' to download feature table submission reports,
'eft' to download feature table artemis reports,
'gff' to download GFF3 reports) |


### /DownloadSequence
This action allow the user to download a stretch sequence
Don't return nothing

| Parameters | Description |
| :-- | :-- |
| contig | Contig name |
| start | Start position |
| end | End position |
| reverseComplement | Do you want a reverse complement? |


