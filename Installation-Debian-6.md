# Installation - Debian 6

## Install requirements

As `root`

Install git

    apt-get install git-core

Clone node.js git repository

    cd /home/<username>
    git clone https://github.com/joyent/node.git
    cd node

Checkout latest stable version

    git checkout v0.10.31

Install node

    make
    make test
    make install

Check node is installed correctly

    node -v
    npm -v

Install some global packages

    npm install -g bower
    npm install -g gulp

    exit

## Install websync

As `<username>`

Get websync

    cd ~
    git clone https://github.com/furier/websync.git
    cd websync
    npm install
    bower install

Build websync

    // Development
    gulp

    // Build for Production
    gulp dist

## Run websync

    cd dist
    node server.js

Now goto [http://localhost:3000](http://localhost:3000)