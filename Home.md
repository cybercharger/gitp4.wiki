# Git P4 Bridge in Java 8
## Goals
* Move code base from P4 to Git
* Git is the main workspace, however, P4 has not been abandoned
* There is still code change from P4 outside the Dev team

## Non-goals
* Fully functional to sync code change between git & p4
* High concurrency

## Work flow
1. Create a clean directory as the target for cloning p4 specific repository;
2. Read all changelists from p4 and git commit them in sequence to keep the history on some level, be aware of that the actual check in time on p4 will not be reflected accordingly, the git commit timestamp is actually applied;
3. A new branch named 'p4-integ' is created after the clone;
4. p4-integ should be clean for code change from p4 only and not code committed from this branch;
5. Create a pull request to master after code sync'd from p4 to p4-integ;
6. Merge the code and use 'submit' to create the p4 changelist containing all changes after the tag 'last_p4_submit';
7. Submit the code in p4, and then update the git tag 'last_p4_submit' to the corresponding git commit.

## How to configure
1. vim ~/.gitconfig
2. add the following lines in it:
`[alias]`
        `p4=!~/bin/gitp4.sh`
3. vim ~/bin/gitp4.sh and input
`$JAVA8_HOME/jre/bin/java -jar ~/bin/gitp4-2.0.0-jar-with-dependencies.jar ${1+"$@"}`, $JAVA8_HOME is where I installed java 8 on my computer. Pay more attention to this  ${1+"$@"}, $* doesn't work well here, because if you pass in some command arguments like --message "this is just a comment", the quotes won't work as you expected but separated by whitespace by shell.
4. save the file

## Preparation
1. Prepare a clean p4 local enlistment for this, do **NOT** make code change on that;
2. git p4 clone & sync will check the target local enlistment, it will complain if there are any p4 opened files;
3. p4 login; I just don't want to solve the trouble of encrypting & decrypting the password and I just don't want to save password unencrypted either, so just do this yourself.

## How to clone
1. Given p4 repository //myproj, which contains //myproj/abc, //myproj/def and //myproj/gitp4;
2. I'd like to move //myproj/gitp4 to git and leave the others as they are;
3. Create a directory on local computer say, ~/gitprojs/gitp4;
4. cd ~/gitprojs/gitp4;
5. run `git p4 clone //myproj/gitp4/...`, be noticed that the trailing **/...**, is really critical, I'll mention this later;
6. Wait for the clone finish;
7. run `cat .gitp4/config` to check that the latest changelist has been cloned.

## How to sync
1. p4 login; 
2. git checkout p4-integ;
3. make sure you're @ ~/gitprojs/gitp4 but not any sub folders;
4. git p4 sync;

## How to submit to p4
1. p4 login;
2. git checkout master;
3. make sure you're @ ~/gitprojs/gitp4 but not any sub folders;
4. git p4 submit;
5. check the changelist on p4 and do the necessary merge or revert the unchanged files;
6. submit the code in p4;
7. git tag last_p4_submit correctly according to the command prompt.

## Profile
Multiple profile are supported since v1.0.3. For example, you have complicated P4 branch strategy for PROD release, so you can create multiple profile under .gitp4/ directory to handle multiple scenarios. Profile is the prefix of 'config' file, say, you can create test.config beside the original config, and specify it by providing `-p/--profile test` to use another configuration.

config
````````````````
    gitp4.submit.ignore=.gitp4\\config
    gitp4.viewmap=dir/,dir2/dir3/,dirN/
    gitp4.submit.branch=master
    gitp4.last.sync=313572
    gitp4.sync.branch=p4-integ
    gitp4.p4repo=//your/project/dev/path/...
````````````````
test.config
````````````````
    gitp4.submit.ignore=.gitp4\\config
    gitp4.viewmap=dir/,dir2/dir3/,dirN/
    gitp4.submit.branch=master
    gitp4.last.sync=313572
    gitp4.sync.branch=p4-integ
    gitp4.p4repo=//your/project/dev/path/...
````````````````


## BE ATTENTION
1. Please always run git p4 under the **root** directory, where you ran the command git p4 clone at, in this case is ~/gitprojs/gitp4. Because the file paths are calculated base on this, I'm lazy and just don't want to make it more complicated to support run it in any sub directories :)
2. A log file named gitp4.log is just at the **root** directory, you can check that for details.