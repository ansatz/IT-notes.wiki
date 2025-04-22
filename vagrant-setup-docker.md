### setup

sync 

### file-name-convention, file-tree

```
[vm]
vagrant/
├─ Vagrantfile
├─ docker-compose.yml
/home/vagrant/
├─ data/
│  ├─ dotfiles/
│  ├─ docker files/
├─ ws/
│  ├─ prj-archive/
│  ├─ prj-data/

[device]
vm/
├─ _ubuntu18/
├─ _flask-app/
├─ bak/
├─ archive/
```

### dotfile

symbolic link in vagrant requires full path from src dot

`ln -s /home/vagrant/dotfiles/.bashrc /home/vagrant/.bashrc`


### launcher

qqVagrant {xquartz, xhost, display}

// ssh _cmd_ ??


### workflow

1. vm -> bak 'current'

2. bak -> archive 'classify'

3. sync vm across devices


### glossary 
host 
guest
provision
provide


### src