To be able to use _websync_ with remote targets you need to add your `ssh` `RSA` key to `authorized_hosts` on the remote target.

_websync_ does not support being prompted for a password so the key needs to be **passwordless**.


### OS X

copy ssh id to target (`brew install ssh-copy-id`)

    ssh-copy-id <username>@<hostname>:<port>

### Ubuntu

copy ssh id to target

    ssh-copy-id <username>@<hostname>:<port>

### Debian

copy ssh id to target

    ssh-copy-id <username>@<hostname>:<port>