# Installation - Ubuntu

## Requirements

- [Git](http://git-scm.com/)
- [node.js](http://nodejs.org/)
- [sshpass](http://sourceforge.net/projects/sshpass/)

## Instructions

Install requirements

    sudo apt-get install git, nodejs, sshpass
    
Install _websync_

    cd ~
    git clone https://github.com/furier/websync.git
    cd websync
    npm install
    npm install -g bower
    bower install
    
Run _websync_

    //Development
    gulp
    
    //Build for production
    gulp dist
    cd dist
    node server.js
    
Use _websync_

goto [`http://localhost:3000`](http://localhost:3000)
    
Depending on how you have configured _websync_ the url above may vary...

## Configurations

    dist/lib/config/env/*.js
    
Configure the `<environment>.js` file you want to run _websync_ with,
and then set the `NODE_ENV` to the appropriate `<environment>` name to load the correct configurations.
    
    dist/lib/config/env/all.js
    
`all.js` will load for all environments.