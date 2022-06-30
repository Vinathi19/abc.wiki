dblab@dblab-OptiPlex-380:~$ git config --global [user.name](http://user.name/)"Vinathi19"
dblab@dblab-OptiPlex-380:~$ git config --global user.email"[209X1A2819@gprec.ac.in](mailto:209X1A2819@gprec.ac.in)"
dblab@dblab-OptiPlex-380:~$ git config --list
dblab@dblab-OptiPlex-380:~$ git config --global [user.name](http://user.name/) "Vinathi19"
dblab@dblab-OptiPlex-380:~$ git config --global user.email "[209X1A2819@gprec.ac.in](mailto:209X1A2819@gprec.ac.in)"
dblab@dblab-OptiPlex-380:~$ git config --list
[user.name](http://user.name/)=Vinathi19
user.email=[209X1A2819@gprec.ac.in](mailto:209X1A2819@gprec.ac.in)
dblab@dblab-OptiPlex-380:~$ gedit .gitconfig
     

dblab@dblab-OptiPlex-380:~$
dblab@dblab-OptiPlex-380:~$
dblab@dblab-OptiPlex-380:~$ mkdir git_workspace
dblab@dblab-OptiPlex-380:~$ git clone "https://github.com/Vinathi19/java"
Cloning into 'java'...
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (4/4), done.
Checking connectivity... done.
dblab@dblab-OptiPlex-380:~$ /git_workspace $
bash: /git_workspace: No such file or directory
dblab@dblab-OptiPlex-380:~$ cd git_workspace
dblab@dblab-OptiPlex-380:~/git_workspace$ git clone "https://github.com/Vinathi19/java"
Cloning into 'java'...
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (4/4), done.
Checking connectivity... done.
dblab@dblab-OptiPlex-380:~/git_workspace$ ls
java
dblab@dblab-OptiPlex-380:~/git_workspace$ cd java
dblab@dblab-OptiPlex-380:~/git_workspace/java$ ls
LICENSE  README.md
dblab@dblab-OptiPlex-380:~/git_workspace/java$ touch Helloworld.Java
dblab@dblab-OptiPlex-380:~/git_workspace/java$ ls
Helloworld.Java  LICENSE  README.md
dblab@dblab-OptiPlex-380:~/git_workspace/java$ gedit Helloworld.Java
dblab@dblab-OptiPlex-380:~/git_workspace/java$ git status
On branch main
Your branch is up-to-date with 'origin/main'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)

Helloworld.Java

nothing added to commit but untracked files present (use "git add" to track)
dblab@dblab-OptiPlex-380:~/git_workspace/java$ git add Helloworld.Java
dblab@dblab-OptiPlex-380:~/git_workspace/java$ git status
On branch main
Your branch is up-to-date with 'origin/main'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

new file:   Helloworld.Java

dblab@dblab-OptiPlex-380:~/git_workspace/java$ git commit -m "first javaprogram"[main 55be0f1] first javaprogram
 1 file changed, 5 insertions(+)
 create mode 100644 Helloworld.Java
dblab@dblab-OptiPlex-380:~/git_workspace/java$ git push -u origin main
Username for 'https://github.com/': Vinathi19
Password for 'https://Vinathi19@github.com/':
Counting objects: 3, done.
Delta compression using up to 2 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 418 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/Vinathi19/java
   43c0910..55be0f1  main -> main
Branch main set up to track remote branch main from origin.
dblab@dblab-OptiPlex-380:~/git_workspace/java$