Supposing you already have installed tools like BLAST+, the platform EGene2 and PostgreSQL. We still need to install Perl libraries and some packages like sqlite3 used by report_html_db results.<br />
```zsh
sudo apt-get install -y libfile-find-rule-perl sqlite3 libdbd-pg-perl libapache2-mod-perl2 wget
```
<br />
There is some libraries to download yet:<br />

```zsh
set PERL_MM_USE_DEFAULT=1
cpan CPAN
cpan Class::Load Class::Load::PP
cpan Class::Load::XS Class::MOP Data::OptList
cpan Moose Moose::Role Moose::Exporter Moose::Util::TypeConstraint
cpan DBIx::Class DBD::Pg Catalyst::Devel Catalyst::Runtime YAML Archive::Zip File::Find::Rule
cpan Catalyst::Action::REST Catalyst::ScriptRunner  Catalyst::View::TT Catalyst::View::JSON Catalyst::Model::DBIC::Schema DBIx::Class::Schema::Loader MooseX::NonMoose DBIx::Class::Helper::ResultSet::SetOperations Catalyst::Restarter Catalyst::Model::Adaptor Catalyst::Model::DBI MooseX::Storage Catalyst::Controller::REST Catalyst::Model::DBIC::Schema Archive::Zip Catalyst::Engine::Apache
cpan Capture::Tiny DBI Task::Catalyst Task::Plack Reindeer
cpan SQL::Library Catalyst::Model::DBI::SQL::Library Catalyst::Model::DBI
cpan LWP::UserAgent::Cached
```
<br />

# Configurations before execute

Here we're going to download some files needed by application's result like [assets.tar.gz](/WendelHime/report_html_db/blob/master/report_html_db/assets.tar.gz) (composed by standard CSS and JavaScript compressed files),  [example.json](/WendelHime/report_html_db/blob/master/report_html_db/example.json) the JSON configuration file([read more here](/WendelHime/report_html_db/wiki/Creating-JSON-file-for-Website-pages)) and [configuration file](/WendelHime/report_html_db/blob/master/report_html_db/example.conf)([read more here](/WendelHime/report_html_db/wiki/Creating-config-file))
```zsh
wget https://github.com/WendelHime/report_html_db/blob/master/report_html_db/assets.tar.gz?raw=true -O “assets.tar.gz”
wget https://raw.githubusercontent.com/WendelHime/report_html_db/master/report_html_db/example.json
wget https://raw.githubusercontent.com/WendelHime/report_html_db/master/report_html_db/example.conf
```

Now we're ready to [run](/WendelHime/report_html_db/wiki/running)
