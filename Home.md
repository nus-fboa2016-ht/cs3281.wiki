# Common Development Environment For Pencilcode Developers

This is basically a vagrant development environment.

## Prerequisites
* Vagrant.
  https://www.vagrantup.com/downloads.html
* VirtualBox
  https://www.virtualbox.org/wiki/Downloads

## Step 1
go to root directory of pencilcode repository and execute

**`vagrant up`**

This will take some time to download and configure the vagrant VM.

## Step 2
to access the development environment,

**`vagrant ssh`**

This will open the bash of the above created vagrant VM. And it will have synced the current folder structure of the pencilcode repository in to '/pencilcode' folder in it.

So, you can start developing using this environment without installing any package since all required packages (node, python ....) have been already installed in the VM for you.