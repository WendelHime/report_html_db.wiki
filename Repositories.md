Repositories package was developed thinking in centralize functions which can be used by another applications, if you need to change something programmatically, you should change this package. This package is composed by two objects

- [BlastRepository](#blastrepository)
- [SearchDatabaseRepository](#searchdatabsaerepository)<br />

SearchDatabaseRepository is located in Organism-Service/lib/Organism/Service/Model/SearchDatabaseRepository.pm, in other words, SearchDatabaseRepository is created by report_html_db.pl script when he's executed.

# BlastRepository
Report_HTML_DB::Repositories::BlastRepository run programs from BLAST+ package and fancy_blast.pl from EGene2<br />

## Methods
### executeBlastSearch
Execute similarity search using BLAST tool, mount a command line and execute
Return a list reference with search result.

| Parameters | Description |
| :-- | :-- |
|$self                   |  scalar instance BlastRepository it self |
|$program                |  scalar with the name of the program |
|$database               |  scalar with the database |
|$fastaSequence          |  scalar with the sequence | 
|$from                   |  scalar from position sequence |
|$to                     |  scalar to position sequence |
|$filter                 |  referenced list with filters |
|$expect                 |  scalar with the expected evalue |
|$matrix                 |  scalar with matrix | 
|$ungappedAlignment      |  scalar with off or on for ungapped alignments |
|$geneticCode            |  scalar with the genetic code |
|$databaseGeneticCode    |  scalar with the database genetic code |
|$frameShiftPenality     |  scalar with the frame shift penality option |
|$alignmentView          |  scalar with the alignment view |
|$descriptions           |  scalar with the quantity of descriptions |
|$alignments             |  scalar with the quantity of alignments |
|$costOpenGap            |  scalar with the cost to open gap |
|$costToExtendGap        |  scalar with the cost to extend a gap |
|$wordSize               |  scalar with the word size |

### fancyBlast
Execute fancy_blast.pl using BLAST result and generate a HTML file with image links
Return 0 for bad status and 1 for everything ok, the file and image was created

| Parameters | Description |
| :-- | :-- |
| $self | Scalar instance BlastRepository it self | 
| $blast | Scalar variable with filepath to BLAST results |
| $output | Scalar variable with filepath to output result from fancy_blast.pl |
| $database | Scalar variable with database code(isn't required |