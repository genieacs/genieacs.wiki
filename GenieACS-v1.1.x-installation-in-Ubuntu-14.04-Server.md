This is a quick and complete guide to have GenieACS v1.1.x running in a clean install of an Ubuntu 14.04 Server using a **root account** (tested). Note that if you want to install in a 32-bit system, you'll have to modify the source, for example, of MongoDB.

## 1. Install Node.js

Version v1.1.x of GenieACS is targeted at NodeJS v7.x:

	curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
	sudo apt-get install -y nodejs build-essential
	
## 2. Install Redis

The best-working Redis server is the one that is in the Ubuntu repositories:

	apt -y install redis-server

## 3. Install MongoDB

As of [here](https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/):

    apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
    echo "deb http://repo.mongodb.org/apt/debian jessie/mongodb-org/3.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
    apt update
    apt install mongodb-org -y

    mkdir -p /data/db

## 4. Install GenieACS

Using yarn:

    curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
    echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
    sudo apt update
    sudo apt install yarn -y

    yarn global add genieacs --prefix /opt
    cd /opt
    ln -s /root/.config/yarn/global/node_modules/genieacs/ .

The last command is to make a soft link, in order to have genieacs directory in the /opt directory.

Or another way to install GenieACS is by cloning the GitHub repository:

	cd /opt
	git clone https://github.com/zaidka/genieacs.git --branch master
	cd genieacs
	npm install
	npm run configure
	npm run compile

The only thing to take into account is that if you follow the last way to install GenieACS, it is not recommended for a production server.

## 5. Install Ruby, Bundler, Rails for the GenieACS GUI install

### Option A) Via rbenv (recommended)

We are going to use ruby, and the best way to manage ruby installations (for me) is via rbenv (Even if you're not going to develop anything in GenieACS). So let's install it! 
Installation guide taken from [here](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-14-04) 

    apt install -y git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev

    cd
    git clone git://github.com/sstephenson/rbenv.git .rbenv
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
    echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
    git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile
    source ~/.bash_profile

    rbenv install -v 2.3.4
    rbenv global 2.3.4
    gem install bundler
    gem install rails
    rbenv rehash

Currently ruby version "2.3.4" is the latest tested option. If ruby fails to install at some point, make sure you have enough RAM.

Sometimes, while doing `gem install rails` it takes too much time. Patiently wait.

Sometimes, installing via `apt install -y ...` provokes an error like "WARNING: The following packages cannot be authenticated!". This can be solved by `apt-get install ...` and then hitting "Y" two times.

Remember to use a root account in this guide.

### Option B) Via package manager

Easier option but not up-to-date

    apt install -y bundler libsqlite3-dev git

## 6. Install GenieACS GUI 

As Zaid recommends [here](https://genieacs.com/docs/), but with some minor changes

    cd /opt/
    git clone -b master https://github.com/zaidka/genieacs-gui
    cd genieacs-gui

    cp config/graphs-sample.json.erb config/graphs.json.erb
    cp config/index_parameters-sample.yml config/index_parameters.yml
    cp config/summary_parameters-sample.yml config/summary_parameters.yml
    cp config/parameters_edit-sample.yml config/parameters_edit.yml
    cp config/parameter_renderers-sample.yml config/parameter_renderers.yml
    cp config/roles-sample.yml config/roles.yml
    cp config/users-sample.yml config/users.yml


### If you selected Option A:
    bundle
    rails db:migrate RAILS_ENV=development

### If you selected Option B:
    bundle

## 7. Installing Phusion Passenger

(Not finished, continue with next point)[---](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-passenger-and-apache-on-ubuntu-14-04), 

## 8. Last scripts

To have it running in the background at boot up, put the following in the Ubuntu `crontab` (Access to it via `crontab -e`).
If you can not find the redis-server binary in /usr/bin, it will be in /home/bin/, so change it if you need it:

	@reboot /usr/bin/mongod > /var/log/mongod.log 2>&1
	@reboot /usr/bin/redis-server > /var/log/redis-server.log 2>&1
	@reboot /opt/bin/genieacs-cwmp > /var/log/genieacs-cwmp.log 2>&1
	@reboot /opt/bin/genieacs-nbi > /var/log/genieacs-nbi.log 2>&1
	@reboot /opt/bin/genieacs-fs > /var/log/genieacs-fs.log 2>&1
	@reboot sh /startup.sh > /var/log/rails.log 2>&1


In `/startup.sh` put the following commands:
	
	cd /opt/genieacs-gui && /opt/genieacs-gui/bin/rails s -b 0.0.0.0 -p 80

Which means, to open the webserver to any IP, listening on port 80

Now, after a reboot, GenieACS should be ready in the navigator at http://Your.Server.IP
### Only if you selected Option A):
In `/opt/genieacs-gui/bin/rails` change the first line. It then will seem equal as:

    #!/root/.rbenv/versions/2.3.4/bin/ruby
    begin
      load File.expand_path('../spring', __FILE__)
    rescue LoadError => e
      raise unless e.message.include?('spring')
    end
    APP_PATH = File.expand_path('../config/application', __dir__)
    require_relative '../config/boot'
    require 'rails/commands'

If you don't change this line, rails app won't work

## 9. Optional Configuration

* In order to remote updates to work, we must change the `FS_IP` in the file `/opt/genieacs/config/config.json`.
If the server have a public IP assigned, then put that public IP. Otherwise, if it's inside a private network, put the private IP of the server.

* In this same file, under `DEBUG`, we can set it to `true`, and the logs from the CPEs will be written to files under the directory `/opt/genieacs/debug/`.

* We will have to change the default user/password of the GUI, that can be found in `/opt/genieacs-gui/config/users.yml`. At the moment, we only have two roles, `admin` and `user`.

* Also, if you want to change the logo, favicon, and some color schema, all of the files are found under `/opt/genieacs-gui/app/assets/`. Tinker with them.

* It is recommended to install [Fail2Ban](http://www.fail2ban.org/wiki/index.php/Main_Page) in your server. Simply an `apt install fail2ban` will do. If you want to tinker, configuration files can be found under `/etc/fail2ban/`. The best option is to create a new file called `jail.local` with the features you need.

* You can also install [log.io](http://logio.org/) to watch the logs in an easy way. We can just install it via `npm install –g log.io –user “root”`. 

We can put the services in crontab, like the following.

    @reboot /usr/local/bin/log.io-server > /var/log/logio-server.log
    @reboot /usr/local/bin/log.io-harvester > /var/log/logio-harvester.log

So that after reboot, they are ready. In order to see the logs in the page http://YourServerIP:28778 you will have to configure the file found at `~/.log.io/harvester.conf`. An example of the contents to see some stats would be:

    exports.config = {
      nodeName: "GenieACS_Server",
      logStreams: {
        GenieACS: [
          "/var/log/genieacs-cwmp.log",
          "/var/log/genieacs-fs.log",
          "/var/log/genieacs-nbi.log" 
        ],
        GenieACSerr: [ 
          "/var/log/genieacs-cwmp-err.log",
          "/var/log/genieacs-fs-err.log",
          "/var/log/genieacs-nbi-err.log"
        ],
        SSH: [
          "/var/log/auth.log"
        ],
        Fail2Ban: [
          "/var/log/fail2ban.log"
        ],
        syslog: [
          "/var/log/syslog"
        ]
      },
      server: {
        host: '0.0.0.0',
        port: 28777
      }
    }

* If your CPEs admit SSL, GenieACS can handle SSL sessions. Follow [this guide](https://github.com/zaidka/genieacs/wiki/GenieACS-SSL) to make it operative.

* To protect the redis server from attacks, you should enable the firewall, because in most instances the port 6379 is unprotected. Please follow [this guide here to enable ufw](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-14-04).

## 10. Common errors

* If, after a reboot, the GUI doesn't work, open `/var/log/rails.log` and see if the last line show as "Exiting". If this is happening, this means that the server is failing to start. To solve it, kill the proccess with the `pid` found in the file `/genieacs-gui/tmp/pids/server.pid`. Then reboot.

* If you can't upload a "big" file to your CPE, even when changing the FS_IP as mentioned earlier, sometimes it's a problem of low availability of RAM. Add more RAM to your server to see if it helps.

* If you have a rails migration error in step 6: check rails version.  Since Rails 5, you’ll have to add the version in the `ActiveRecord::Migration_ parameter` by edtintig the files within `/opt/genieacs-gui/db/migrate/`. Assuming version 5.1, change the parameter to `ActiveRecord::Migration[5.1]`  ie.[here](https://stackoverflow.com/questions/44414377/why-is-my-rails-dbmigrate-not-working).
