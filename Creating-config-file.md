The script requires a config file that contains filepaths, title page, organism name and colors of the page. You can edit the following [example](/WendelHime/report_html_db/tree/master/report_html_db/example.conf "ALT TEXT") based on your filepaths results.

***

# organism_name
The parameter **organism_name** defines the directories and coordinates to application results like:<br /><br />
`organism_name=Curtobacterium`<br /><br />
So the result directories should be something like:<br />
Curtobacterium_Services<br />
Curtobacterium_Website<br />

# fasta_dir
Set directory that storage fasta files from the sequences, the directory gonna be created in both applications(Services and Website) in root directory<br /><br />
`fasta_dir=seq`<br /><br />

# aa_fasta_dir
Set directory that storage amino acids fasta files from the sequences, the directory gonna be created in both applications(Services and Website) in root directory<br /><br />
`aa_fasta_dir=orfs_aa`<br /><br />

# nt_fasta_dir
Set directory that storage nucleotidic fasta files from the sequences, the directory gonna be created in both applications(Services and Website) in root directory<br /><br />
`nt_fasta_dir=orfs_nt`<br /><br />

# infernal_output_file
Set the prefix name of infernal output files<br />
`infernal_output_file=infernal`<br /><br />


# infernal_output_file
Set the prefix name of infernal output files<br />
`infernal_output_file=infernal`<br /><br />

# alienhunter_output_file
Set the prefix name of alienhunter output files<br /><br />
`alienhunter_output_file=alienhunter`<br /><br />

# reports_global_analyses
Set **all** directories to be used in Global Analyses reports page (**all** reports should be defined also in [JSON file](/WendelHime/report_html_db/tree/master/report_html_db/example.json "ALT TEXT")).<br />
**At this moment, because of an error, all filepaths should reference a file that can not exists, but must reference a file inside of the directory**<br /><br />
`reports_global_analyses=/home/wendelhlc/teste_database/upload_xml/output_dir/go_report/go_mapping.html;/home/wendelhlc/teste_database/upload_xml/output_dir/eggnog_report/classes.html;/home/wendelhlc/teste_database/upload_xml/output_dir/kegg_report/classes.html;/home/wendelhlc/teste_database/upload_xml/output_dir/kegg_organism_report/classes.html`<br /><br />

# report_feature_table_submission_dir
Set genbank reports filepath to be presented in Downloads page<br />
The link should exist in [JSON file](/WendelHime/report_html_db/tree/master/report_html_db/example.json "ALT TEXT")<br /><br />
`report_feature_table_submission_dir = /home/wendelhlc/teste_database/upload_xml/output_dir/genbank_report`<br /><br />

# report_feature_table_artemis_dir
Set artemis reports filepath to be presented in Downloads page<br />
The link should exist in [JSON file](/WendelHime/report_html_db/tree/master/report_html_db/example.json "ALT TEXT")<br /><br />
`report_feature_table_artemis_dir = /home/wendelhlc/teste_database/upload_xml/output_dir/artemis_report`<br /><br />

# report_gff_dir
Set GFF reports filepath to be presented in Downloads page<br />
The link should exist in [JSON file](/WendelHime/report_html_db/tree/master/report_html_db/example.json "ALT TEXT")<br /><br />
`report_gff_dir = /home/wendelhlc/teste_database/upload_xml/output_dir/gff3_dir`<br /><br />

# TCDB_file
Set TCDB file data<br /><br />
`TCDB_file=/usr/local/genome/databases/TCDB/TCDB_ID_list`<br /><br />

# ko_file
Set kegg filepath<br /><br />
`ko_file= /usr/local/genome/databases/kegg/ko/ko`<br /><br />

# homepage_text_file
Set the filepath to [JSON file](/WendelHime/report_html_db/tree/master/report_html_db/example.json "ALT TEXT") with the data to be used in page result <br /><br />
`homepage_text_file = /home/wendelhlc/teste_database/upload_xml/curtobacterium.json`<br /><br />

# homepage_title
Set homepage title<br /><br />
`homepage_title = "<i>Epicoccum nigrum</i> genome project"`<br /><br />

# homepage_image_organism
Set image organism to be presented in homepage<br /><br />
`homepage_image_organism = /home/wendelhlc/Imagens/curtobacterium.jpg` <br /><br />

# filepath_log
Set filepath log<br /><br />
`filepath_log = /home/wendelhlc/teste_database/upload_xml/epicoccum/output/report_html_db.log`<br /><br />

# component_name_list
Set component list <br /><br />
`component_name_list = annotation_trf.pl;annotation_trna.pl;annotation_alienhunter.pl;annotation_infernal.pl;annotation_rnammer.pl;annotation_transterm.pl;annotation_rbsfinder.pl;annotation_bigpi.pl;annotation_predgpi.pl;annotation_tcdb.pl;annotation_phobius.pl;annotation_tmhmm.pl;annotation_signalP.pl;annotation_blast.pl;annotation_rpsblast.pl;annotation_interpro.pl;annotation_orthology.pl;annotation_pathways.pl;annotation_mreps.pl;annotation_glimmer3.pl;annotation_hmmer.pl;annotation_dgpi.pl;upload_prediction.pl`

# annotation_dir
Set path to annotation directory (where you can find results of annotation components)<br /><br />
`annotation_dir=/home/wendelhlc/teste_database/upload_xml/epicoccum/output`

# filepath_assets
Set filepath for assets.tar.gz file, you can [download here](https://github.com/WendelHime/report_html_db/blob/master/report_html_db/assets.tar.gz?raw=true)
`filepath_assets=/home/wendelhlc/git/report_html_db/report_html_db/assets.tar.gz`
# Colors parameters
The following parameters can be used to set colors of the page:<br /><br />
`color_primary = "#94618e"`<br />
`color_accent = "#94618e"`<br />
`color_primary_text = "#FFF"`<br />
`color_accent_text = "#FFF"`<br />
`color_menu = "#49274A"`<br />
`color_background = "#F8EEE7"`<br />
`color_footer = "#F4DECB"`<br />
`color_footer_text = "#333"` <br /><br />
In [config file example](/WendelHime/report_html_db/tree/master/report_html_db/example.conf "ALT TEXT") exists 10 sets of colors available, you're free to change any of those parameters
