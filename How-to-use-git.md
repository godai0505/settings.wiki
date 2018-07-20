# Install Git

* Install Command for ubuntu
```
$ sudo apt-get install git-all
```

* Install Command for centos
```
$ sudo yum install git-all
```

* Installされたかの確認(versionが表示されればOK)
```
$ git --version
git version 1.9.1
```

---

# Update git

* Update Command
```
$ cd /usr/local/src/
$ git clone git://git.kernel.org/pub/scm/git/git.git
$ cd git
$ make prefix=/usr/local all
$ make prefix=/usr/local install
$ git --version
git version 最新version
```

* Updateされたかの確認(versionが表示されればOK)
```
$ git --version
git version 1.9.1
```

---

# Trouble Shooting

* installerをupdateしてみる
```
```