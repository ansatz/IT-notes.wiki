The MacBookPro(mbp) is a peripheral device.  Its usage is blender, anki, and reading.  Setup is with Vagrant and Docker- to match the main device (ubuntu).

### design/documentation-advice
struct: one sentence per line

concise: active/positive

design: light-weight and flexible, using tests and basic cases

Use descriptive names and create symlink or alias with abbreviated mnemonics. ?? alias vs symlink

Think about naming convention; seems similar to data-driven-design.

### filename-convention

Directories in $home have the following the pattern:

`workspace_[device]/ bak_[device] archive_[device]`

workspace_macbookpro/workspace -> ws
workspace_macbookpro/data -> dt
workspace_macbookpro/_[vagrantversion] -> vm

This can be in both the device and vm/docker.

/home/vagrant/data -> dt
/home/vagrant/workspace -> ws
 

### file-tree

```
[vm]
vagrant/
├─ Vagrantfile
├─ docker-compose.yml
/home/vagrant/
├─ data/
│  ├─ dotfiles/
│  ├─ dockerfiles/
├─ ws/
│  ├─ prj-archive/
│  ├─ prj-data/

[device]
$home/
├─ vm/
|  ├─_ubuntu18/
|  ├─ _flask-app/
|  ├─ ws/
|  ├─ data/
├─ bak/
├─ archive/
```

workspace-device

### workflow

1. vm -> bak 'current'

2. bak -> archive 'classify'

3. sync vm across devices

### Vagrantfile

Each _[dir]/ {os, prj, app} has its own Vagrantfile and docker-compose.yml file.

`config.vm.synced_folder "/Users/gobindsingh/vm/ws", "/home/vagrant/ws", create: true`
`config.vm.synced_folder "/Users/gobindsingh/vm/data", "/home/vagrant/data", create: true`

(Multi-machine, multiple boxes per 1 Vagrantfile is another approach).

### dotfile

1. git clone

2. symbolic link in vagrant requires full path from src dot

`ln -s /home/vagrant/dotfiles/.bashrc /home/vagrant/.bashrc`


### launcher

qqVagrant {xquartz, xhost, display}

// ssh _cmd_ ??

### docker

#### access docker-compose from another dir:

`docker-compose -f /path/to/dockerfile-compose.yml`

#### docker-compose access dir outside its own:

```
version: "3.8"
services:
  your_service:
    image: your_image
    volumes:
      - /path/on/host:/path/in/container
```
absolute path, outside docker-compose.yml dir




### glossary 
host 
guest
provision
provide


### src
[dockerfile ref other dir](https://stackoverflow.com/questions/65594752/docker-compose-how-to-reference-files-in-other-directories)

[ docker docs](https://docs.docker.com/reference/compose-file/services/)

[ vagrant docs](https://developer.hashicorp.com/vagrant/docs/synced-folders/basic_usage)



