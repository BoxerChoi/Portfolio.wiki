*** Generate SSH Key (need to create passphase)**
$ ssh-keygen -t rsa -C "sh20151889@gmail.com" -f "Portfolio"
$ ssh-keygen -t rsa -C "sh20151889@gmail.com" -f "Coffee-Break"

*** Add Ssh-key through Git bash shell**
$ ssh-add /c/Users/mkchoi/.ssh/Portfolio
$ ssh-add /c/Users/mkchoi/.ssh/Coffee-Break

*** Test connection**
$ ssh -T git@github.com
$ ssh -T -ai /c/Users/mkchoi/.ssh/Portfolio git@github.com
$ ssh -T -ai /c/Users/mkchoi/.ssh/id_rsa git@github.com

*** Configure ssh key for each repo's directory (set up on each project directory in .git folder) **
$ git config core.sshCommand "ssh -i /c/Users/mkchoi/.ssh/Portfolio -F /dev/null"
$ git config core.sshCommand "ssh -i /c/Users/mkchoi/.ssh/id_rsa -F /dev/null"

*** Sign up public keys(.pub) on each Repository's setting menu**
(Settings -> Deploy Keys -> Paste .pub contents)