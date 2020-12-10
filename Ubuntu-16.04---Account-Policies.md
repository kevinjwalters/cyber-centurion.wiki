# Ubuntu 16.04 - Account Policies

## Background

## Administration

## Further Reading

### Home Directory Location

The home directory can be set to _anywhere_ in the file system including directories which do not exist. Human accounts will often be in the same directory and often in `/home` but this is not guaranteed and should not be assumed.

Here is a summary counting the number of occurrence of the first directory in a path (home directory of `/var/run/sshd` would show up as `/var`):

```
$ getent passwd | awk -F: '{ split($6, dirs, "/"); print "/" dirs[2];}' | sort | uniq -c
      1 /
      3 /bin
      1 /dev
     23 /home
      3 /nonexistent
      1 /proc
      1 /root
      5 /run
      2 /usr
     22 /var
```

Here's what some of the directories look like, first five, both the shell wildcard `*` expansion and `ls` are alphabetically ordered:

``` 
$ ls -ld /home/* | head -5
drwxr-xr-x 11 bcoolidge  bcoolidge  4096 Nov 30 20:11 /home/bcoolidge
drwxr-xr-x 11 jwinnfield jwinnfield 4096 Nov 30 20:11 /home/jwinnfield
drwxr-xr-x 14 marwallace marwallace 4096 Nov 30 20:11 /home/marwallace
drwxr-xr-x 11 miawallace miawallace 4096 Nov 30 20:11 /home/miawallace
drwxr-xr-x 20 vvega      vvega      4096 Dec 10 15:21 /home/vvega
```
