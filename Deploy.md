In this documentation we're going to show three ways to deploy/turn available the generated results from `report_html_db.pl`. See by yourself the options and choose which one is more conviniet for your case.

* [Lightweight mode](#lightweight-mode)
* [Apache](#apache)
* [Docker](#docker)

# Considerations  

## Move projects
If you move the applications to another server, you'll need to set the filepath from SQLite database.db in `Organism-Website/lib/Organism/Website/Model/Basic.pm`.

```perl
__PACKAGE__->config(
    schema_class => 'Organism::Website::Basic',

    connect_info => {
        # Add in next line filepath for database.db
        dsn => 'dbi:SQLite:/var/www/organism/Organism-Website/database.db',
        user => '',
        password => '',
        on_connect_do => q{PRAGMA foreign_keys = ON;PRAGMA encoding='UTF-8'},
    }
);
```

## Database connection
If you want to change connection with database you'll need to access `Organism-Services/lib/Organism/Services/Model/SearchDatabaseRepository.pm` and change:

```perl
 __PACKAGE__->config(
    dsn      => "dbi:Pg:dbname=databaseName;host=address",
    user     => "username",
    password => "password",
    options  => {},
);
```

## Set REST URL for Services in Website application
If you want to set REST endpoint variable which will be used by Website application, you'll need to change `Organism-Website/organism_website.conf`:

```yml
rest_endpoint http://127.0.0.1/organism_services
```

# Lightweight mode
I recommend use this mode when you want to run locally, see how it works, and execte some tests. Please, always after run, make your own tests and see if everything is right for you.<br />
Both application results have been developed using Catalyst Web Framework, the framework provides the possibility to run a local server script, you can run both of them with the following commands:

```zsh
./Organism-Services/script/organism_services_server.pl -p3000 -r &
./Organism-Website/script/organism_website_server.pl -p80 -r &
```

You'll be able to access website in [http://localhost](http://localhost) and you can access services endpoint in [http://localhost:3000](http://localhost:3000).<br /> 

# Apache
 I recommend use this mode when you want to have a real service to share, log control, and you have a minimal notion about what the hell are you doing.
You'll need to install some dependences:

```zsh
sudo apt install apache2 libapache2-mod-perl2 
cpan Catalyst::Engine::Apache
```

If everything is right, you can active perl module for apache2:

```zsh
sudo a2enmod perl
```

Apache by default have a configuration file for websites available in `/etc/apache2/sites-available/000-default.conf`, if you don't have created any service before, you can use this config file. 

```apache
<VirtualHost *:80>
# The ServerName directive sets the request scheme, hostname and port that
# the server uses to identify itself. This is used when creating
# redirection URLs. In the context of virtual hosts, the ServerName
# specifies what hostname must appear in the request's Host: header to
# match this virtual host. For the default virtual host (this file) this
# value is not decisive as it is used as a last resort host regardless.
# However, you must set it for any further virtual host explicitly.
#ServerName www.example.com

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html

# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
# error, crit, alert, emerg.
# It is also possible to configure the loglevel for particular
# modules, e.g.
#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined


	<Directory /var/www/html/>
		Options Indexes FollowSymLinks MultiViews
		AllowOverride AuthConfig
		Order allow,deny
		allow from all
	</Directory>

	PerlOptions +Parent
	PerlSwitches -I/usr/local/lib/x86_64-linux-gnu/perl/5.22.1 -I/usr/local/share/perl/5.22.1 -I/usr/lib/x86_64-linux-gnu/perl/5.22 -I/ONE/FILEPATH/ABOVE/Report_HTML_DB/ -I/usr/local/genome/egene2/bin -I/var/www/organism/Organism-Services/lib -I/var/www/organism/Organism-Website/lib 

	<Location /organism_services>
		SetHandler modperl
		PerlResponseHandler Organism::Services
	</Location>

	<Location /organism>
		SetHandler modperl
		PerlResponseHandler Organism::Website
	</Location>


	Alias /assets /var/www/organism/Organism-Website/root/assets
	<Directory /var/www/organism/Organism-Website/root/assets>
		Require all granted
		Options FollowSymLinks
	</Directory>
# For most configuration files from conf-available/, which are
# enabled or disabled at a global level, it is possible to
# include a line for only one particular virtual host. For example the
# following line enables the CGI configuration for this host only
# after it has been globally disabled with "a2disconf".
#Include conf-available/serve-cgi-bin.conf
</VirtualHost>

```

Be carefully with `PerlSwitches` parameter, you should pass define to apache2 the perl libraries paths using -I before every path, **EVERY PERL LIBRARY THAT ISN'T RELATED TO THE PROJECT AND YOU WANT TO USE, SHOULD BE PASSED BEFORE THE LIBRARIES APPLICATION PATH!**. I spend some fucking couple hours discovering about this.<br />

If you see carefully, you'll need to set minimally the filepath which Report_HTML_DB is, the filepaths for lib applications to be runned. Here  `<Location /organism_services>` you can set URL path to access service or website, change it. You'll need to change this to: `PerlResponseHandler Organism::Services` change Organism by your organism first name. Finally there is an Alias we created to set a URL to access assets filepath by Website application, if you add more applications from `report_html_db.pl` you should add the assets file of the new project to the directory defined.<br />

Now, see [considerations](#considerations) and execute the following commands to finnaly turn this shit available:

```zsh
#activate perl lib apache
sudo a2enmod perl
#activate site configuration
sudo a2ensite 000-default
#restart apache service
sudo /etc/init.d/apache2 restart
```

