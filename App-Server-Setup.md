Install the basic stuff.

    $ sudo apt-get update
    $ sudo apt-get install language-pack-en -y
    $ sudo apt-get install gcc make build-essential libssl-dev -y
    $ sudo apt-get install git -y

Install Apache for reverse proxying to Node.

    $ sudo apt-get install apache2 -y
    $ sudo apt-get install libapache2-mod-proxy-html libxml2-dev -y
    $ sudo a2enmod
        proxy proxy_ajp proxy_http rewrite deflate headers proxy_balancer proxy_connect proxy_html
    $ sudo /etc/init.d/apache2 reload

Setup the reverse proxy.

    $ sudo nano /etc/apache2/sites-enabled/000-default.conf
        <VirtualHost *:80>
            ServerName mymusichawk.com
            ProxyPass / http://0.0.0.0:4000/
            ProxyPassReverse / http://0.0.0.0:4000/
        </VirtualHost>

        <VirtualHost *:80>
            ServerAlias *.mymusichawk.com
            ProxyPass / http://0.0.0.0:4000/
            ProxyPassReverse / http://0.0.0.0:4000/
        </VirtualHost>
    $ sudo /etc/init.d/apache2 reload

Install MongoDB.

    $ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    $ echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
    $ sudo apt-get update
    $ sudo apt-get install -y mongodb-org

Disable transparent huge pages because Mongo doesn't like it.

    $ sudo nano /etc/rc.local
        mongo_restart=0

        if test -f /sys/kernel/mm/transparent_hugepage/enabled; then
            mongo_restart=1
            echo never > /sys/kernel/mm/transparent_hugepage/enabled
        fi

        if test -f /sys/kernel/mm/transparent_hugepage/defrag; then
            mongo_restart=1
            echo never > /sys/kernel/mm/transparent_hugepage/defrag
        fi

        if [ "$mongo_restart" = 1 ]; then
            service mongod restart
        fi

Create some Mongo users.

    $ mongo
      > use admin
      > db.createUser({ user: "admin", pwd: "admin", roles: [ "root" ] })
      > db.auth("admin", "admin")
      > use hawk
      > db.createUser({ user: "hawk", pwd: "hawk", roles: [ { role: "dbOwner", db: "hawk" } ] })
      > exit

Install Ruby via rbenv.

    $ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    $ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    $ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    $ git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash
    $ source ~/.bashrc
    $ rbenv install 2.1.0
    $ rbenv global 2.1.0

Install some Ruby gems we need.

    $ gem install compass

Install Node v0.12.0 via NVM.

    $ curl https://raw.githubusercontent.com/creationix/nvm/v0.24.0/install.sh | bash
    $ nvm install 0.12.0
    $ nvm alias default v0.12.0
    $ nvm use default

Install our global Node package dependencies.

    $ npm install -g pm2 bower

Make sure .bashrc executes even in non-interactive mode by commenting out this case statement. This makes sure that our deployment scripts have access to NVM and Node.

    $ nano ~/.bashrc
        # If not running interactively, don't do anything
        # case $- in
        #    *i*) ;;
        #      *) return;;
        # esac

Export the AWS access key environment variables.

    $ echo -e 'export AWS_ACCESS_KEY_ID=XXXXXXXXXXXXXXXXXXXX\nexport AWS_SECRET_ACCESS_KEY=XXXXXXXXXXXXXXXXXXXX' >> ~/.bashrc

Export the session key environment variables (you can generate session keys at http://randomkeygen.com/).

    $ echo -e 'export HAWK_APP_KEY=hawk.sid\nexport HAWK_APP_SECRET=XXXXXXXXXXXXXXXXXXXX' >> ~/.bashrc

Create a home for Hawk!

    $ sudo mkdir /var/www/hawk
    $ sudo chown ubuntu /var/www/hawk

Make PM2 spawn it's daemon on startup.

    $ sudo env PATH=$PATH:/home/ubuntu/.nvm/versions/node/v0.12.0/bin pm2 startup ubuntu -u ubuntu

From your development machine in the Hawk repo, setup the deployment environment (make sure you update ecosystem.json with the IP address of the server, and update your SSH config to use the write key).

    $ pm2 deploy ecosystem.json production setup

Then deploy the app!

    $ npm run deploy
