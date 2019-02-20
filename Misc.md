docker related videos
```
https://training.docker.com/introduction-to-docker
https://training.docker.com/docker-fundamentals
https://training.docker.com/docker-operation
```

To Mount /mnt/<folder> : sudo mount <take id from fdisk -l> /mnt/aditya/

Option add in container to run gdb
--security-opt seccomp=unconfined

http://www.baeldung.com/tomcat-deploy-war -- how to deploy war on tomcat
start or restart postgreSQL --  sudo /etc/init.d/postgresql restart  

For docker installation , we don't need to modify docker.service and docker opts. Instead, just create  /etc/docker/daemon.json.   Example below
```
{
    "experimental" : true,
    "storage-driver" : "devicemapper",
    "storage-opts" : [
        "dm.basesize=150G"
    ],
    "graph": "/scratch/ecos0055/docker_14032018"
}
```

storage driver - https://docs.docker.com/storage/storagedriver/select-storage-driver/

Create Patch:
`$ diff -u oldfile-name-here newfile-name-here > patch.diff`

Apply Patch:
`patch xyz.c < patch.diff`
where xyz.c is to be the file on which patch needs to be applied

Run this command to find the memory consuming folders if your /dev is full
du -ah /directory/here | sort -h -r | head -n 10

Steps to delete commits on git
```
git rebase -i HEAD~n where n is the no of commmits you want to delete
now change push to delete/ d against the commits you want to delete.
save the file
git push origin +master
```

Links referred
https://stackoverflow.com/questions/448919/how-can-i-remove-a-commit-on-github
http://www-cs-students.stanford.edu/~blynn/gitmagic/ch05.html#_8230_and_then_some

Steps while creating PR for scripts.
```
git clone <fork>
cd Scripts
git remote add upstream <loz-scripts>
git fetch upstream
git rebase upstream/master  ---> this is to keep your repo sync
git push origin master
git checkout -b package     [assume ur on master]
git add --all  or <filename>
git commit -m "Changes"
git push origin package
```

