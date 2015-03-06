Install the basic stuff.

    $ sudo apt-get update
    $ sudo apt-get install language-pack-en -y
    $ sudo apt-get install gcc make build-essential libssl-dev -y
    $ sudo apt-get install git -y

Enable password based SSH access from the Hawk app server.

    $ sudo passwd ubuntu
    $ sudo nano /etc/ssh/sshd_config
        Match address 172.31.37.138
            PasswordAuthentication yes
    $ sudo service ssh restart

Install Postgre.

    $ sudo apt-get install postgresql-9.3 postgresql-server-dev-9.3 postgresql-contrib-9.3 postgresql-plperl-9.3 -y

Start following the instructions at https://github.com/metabrainz/musicbrainz-server/blob/master/INSTALL.md.

Server configuration.

    $ git clone --recursive git://github.com/metabrainz/musicbrainz-server.git
    $ cd musicbrainz-server
    $ cp lib/DBDefs.pm.sample lib/DBDefs.pm
    $ nano lib/DBDefs.pm
        SYSTEM => {
            database => "template1",
            username => "postgres",
            password => "postgres",

        sub REPLICATION_TYPE { RT_STANDALONE }

Installing perl dependencies.

    $ sudo apt-get install libxml2-dev libpq-dev libexpat1-dev libdb-dev libicu-dev liblocal-lib-perl cpanminus -y
    $ echo 'eval $( perl -Mlocal::lib )' >> ~/.bashrc
    $ source ~/.bashrc
    $ sudo apt-get install libjson-xs-perl -y
    $ cpanm --installdeps --notest .
    $ cpanm SARTAK/MooseX-Role-Parameterized-1.02.tar.gz

Install PostgreSQL extensions.

    $ cd postgresql-musicbrainz-unaccent
    $ make
    $ sudo make install
    $ cd ..

    $ sudo apt-get install libicu-dev

    $ cd postgresql-musicbrainz-collate
    $ make
    $ sudo make install
    $ cd ..

Setup PostgreSQL authentication

    $ sudo passwd postgres
    $ su - postgres
    $ psql
        \passwd postgres
    $ nano /etc/postgresql/9.3/main/pg_hba.conf
        host all all 0.0.0.0/0 md5 # allow all users to login via TCP using password auth
        local all all md5 # allow all users to login locally using password auth
    $ nano /etc/postgresql/9.3/main/postgresql.conf
        listen_addresses = '*' # listen for TCP connections on all IP addresses
    $ sudo /etc/init.d/postgresql restart

Setup the musicbrainz PostgreSQL user and database.

    $ createuser -rlP musicbrainz # role login pwprompt
    $ createdb --owner musicbrainz --encoding=UNICODE musicbrainz
    $ psql
        ALTER USER musicbrainz WITH SUPERUSER;
        \q
    $ exit

Create the .pgpass file to enable automatic authentication to the musicbrainz database

    $ nano ~/.pgpass
        *:*:*:musicbrainz:musicbrainz
    $ chmod 600 ~/.pgpass

Create the database.

    $ ./admin/InitDb.pl --createdb --clean

Install Ruby via rbenv.

    $ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    $ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    $ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    $ git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash
    $ source ~/.bashrc
    $ rbenv install 2.1.0
    $ rbenv global 2.1.0

Install the MusicBrainz database dump downloader gem.

    $ gem install mbdump_downloader

Make sure .bashrc executes even in non-interactive mode by commenting out this case statement. This makes sure that our deployment scripts have access to NVM and Node.

    $ nano ~/.bashrc
        # If not running interactively, don't do anything
        # case $- in
        #    *i*) ;;
        #      *) return;;
        # esac
