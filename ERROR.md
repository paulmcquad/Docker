# ERROR

permission denied while trying to connect to the docker API at unix:///var/run/docker.sock

## Fix

sudo usermod -aG docker "$USER"

usermod: group 'docker' does not exist


sudo groupadd docker && sudo usermod -aG docker "$USER"
