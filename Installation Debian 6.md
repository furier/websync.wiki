# Installation - Debian 6

## Install requirements

As `root`

Install git

    apt-get install git-core, sshpass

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

## Install _websync_

As `<username>`

Get _websync_

    cd ~
    git clone https://github.com/furier/websync.git
    cd websync
    npm install
    bower install

Build _websync_

    // Development
    gulp

    // Build for Production
    gulp dist

## Run _websync_

    cd dist
    node server.js

To use _websync_ goto [`http://localhost:3000`](http://localhost:3000)
    
Depending on how you have configured _websync_ the url above may vary...

## Configurations

    dist/lib/config/env/*.js
    
Configure the `<environment>.js` file you want to run _websync_ with,
and then set the `NODE_ENV` to the appropriate `<environment>` name to load the correct configurations.
    
    dist/lib/config/env/all.js
    
`all.js` will load for all environments.