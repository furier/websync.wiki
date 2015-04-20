# Installation - OS X

## Requirements

- [Homebrew](http://brew.sh/)
- [Git](http://git-scm.com/)
- [node.js](http://nodejs.org/)
- [ssh-copy-id](http://linux.die.net/man/1/ssh-copy-id)
- [sshpass](http://sourceforge.net/projects/sshpass/)

## Install requirements

    brew install git
    brew install node
    brew install ssh-copy-id
    brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb
    
## Install _websync_

Get _websync_

    cd ~
    git clone https://github.com/furier/websync.git
    cd websync
    npm install
    npm install -g bower
    bower install

Build _websync_

    //Development
    gulp
    
    //Build for production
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