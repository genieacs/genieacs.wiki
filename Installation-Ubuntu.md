Beside the installation guide on the main page, here is a guide to install GenieACS off a freshly installed Ubuntu 14.04 LTS, be it on a virtual box or within a full Ubuntu OS install. The guide ist mostly based on a similar guide at [tr069.wordpress.com](http://tr069.wordpress.com/2014/03/26/installing-genieacs-on-precise-pangolin/), with some minor adjustments.

### Prequisites and basic components

First you should install the following prequisites

> apt-get install g++ zlib1g-dev libssl-dev build-essential openssl libreadline6 libreadline6-dev zlib1g libsqlite3-0 libsqlite3-dev sqlite libxml2 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion tcl git

After installing all the prequisites, you then should get the latest source code for the necessary components.

[Ruby](https://www.ruby-lang.org/en/downloads/):
> tar -zxvf *.tar.gz<br/>
> cd rub-2.1.2<br/>
> ./configure<br/>
> make<br/>
> make install<br/>
> gem install rails<br/>
> gem install bundle --pre<br/>

If an error with readline occurs while the "make" step, see here for a [Readline Patch] (https://github.com/sstephenson/ruby-build/issues/526#issuecomment-37932244). Even if it's intended for Ruby 2.1.1, it should work with Ruby 2.1.2 too.

[Node.js](http://nodejs.org/download/):
> tar -zxvf *.tar.gz<br/>
> cd node-v0.10.28<br/>
> ./configure<br/>
> make<br/>
> make install<br/>

[Redis](http://redis.io/download):
> tar -zxvf *.tar.gz<br/>
> cd redis-2.8.9<br/>
> make<br/>
> make test<br/>
> make install<br/>

[MongoDB](http://www.mongodb.org/downloads):
I didn't used the one from their website, used the version from the ubuntu repository

> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10<br/>
> echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list<br/>
> sudo apt-get update<br/>
> sudo apt-get install mongodb-org<br/>


### Install GenieACS itself:

I installed GenieACS into my home directory, most of the guides I saw (Zaid advices that too) said /opt. I did install from the Git

> git clone https://github.com/zaidka/genieacs.git<br/>
> cd genieacs<br/>
> npm install<br/>


### Install GenieACS-GUI:

> git clone https://github.com/zaidka/genieacs-gui<br/>
> cd genieacs-gui<br/>
> bundle<br>

After all those steps GenieACS and it's GUI should be installed properly and is ready for the first start.
