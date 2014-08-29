# Installation Debian 6

## as `Root`

### get git
    apt-get install git-core
    cd /home/<username>

### clone node git repo
    git clone https://github.com/joyent/node.git
    cd node

### checkout latest stable version
    git checkout v0.10.31

### install node
    make
    make test
    make install

### Check node is installed correctly
    node -v
    npm -v

### Install some global packages
    npm install -g bower
    npm install -g gulp

    exit

## as `<username>`

### get websync
    cd ~
    git clone https://github.com/furier/websync.git
    cd websync
    npm install
    bower install

### build websync
    gulp dist

### run websync
    cd dist
    node server.js