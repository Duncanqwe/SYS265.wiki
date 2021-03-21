Setting up Netplan for static network
```
network:
  ethernets:
    ens160:
      addresses: [10.0.5.12/24]
      gateway4: 10.0.5.2
      nameservers:
        addresses: [10.0.5.5, 10.0.5.2]
  version: 2
```

if you get the error:

failed to start networkmanager.service: unit networkmanager.service not found

run the command `sudo netplan generate`

Update Hostname `sudo hostname set-hostname "hostname"`

To make a sudo user on Ubuntu `usermod -aG sudo username`

Follow the first three steps to set up: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

Follow the first step to set up docker compose: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

Docker Run Commands Page: https://docs.docker.com/engine/reference/commandline/run/

To open a port on linux: `ss -na | grep :(port)`