# Setup
Supposing you already have installed tools like BLAST+, the platform EGene2, PostgreSQL. We still need to install some perl libraries used by the application results located in CPAN repository, using the command cpan and apt-get to install another dependences, and wget to download a compressed file with the files CSS, JavaScript.

    sudo apt-get install -y libfile-find-rule-perl sqlite3 libdbd-pg-perl libapache2-mod-perl2
    #we are using the environment variable PERL_MM_USE_DEFAULT=1 to install all dependences of the package autommaticaly
    set PERL_MM_USE_DEFAULT=1
    cpan CPAN
    cpan Class::Load Class::Load::PP
    cpan Class::Load::XS Class::MOP Data::OptList
    cpan Moose Moose::Role Moose::Exporter Moose::Util::TypeConstraint
    cpan DBIx::Class DBD::Pg Catalyst::Devel Catalyst::Runtime YAML Archive::Zip File::Find::Rule
    cpan Catalyst::Action::REST Catalyst::ScriptRunner  Catalyst::View::TT Catalyst::View::JSON Catalyst::Model::DBIC::Schema DBIx::Class::Schema::Loader MooseX::NonMoose DBIx::Class::Helper::ResultSet::SetOperations Catalyst::Restarter Catalyst::Model::Adaptor Catalyst::Model::DBI MooseX::Storage Catalyst::Controller::REST Catalyst::Model::DBIC::Schema Archive::Zip Catalyst::Engine::Apache
    cpan Capture::Tiny DBI Task::Catalyst Task::Plack Reindeer
    cpan SQL::Library Catalyst::Model::DBI::SQL::Library Catalyst::Model::DBI
    wget https://github.com/WendelHime/report_html_db/blob/master/report_html_db/assets.tar.gz?raw=true -O “assets.tar.gz”
    wget https://raw.githubusercontent.com/WendelHime/report_html_db/master/report_html_db/example.json

