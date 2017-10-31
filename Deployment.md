### Deployment

Make sure you have access to the command line on ubuntu ec2 instance.

## install Dependancies

- sudo apt-get install build-essential golang golang-go git
- curl https://glide.sh/get | sh
- curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
- sudo apt-get install -y nodejs
- sudo npm install -g yarn
- sudo add-apt-repository ppa:masterminds/glide && sudo apt-get update
- sudo apt-get install glide
- glide up

## Set GOPATH

- vi .profile 
- i
- add export GOPATH = $HOME/go
- save

## Clone app

Clone from github

## Serve

Todo