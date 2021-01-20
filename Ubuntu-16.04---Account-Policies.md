# Ubuntu 16.04 - Account Policies

## Background

TODO - write about the peculiar world of minimum password durations.

[Pluggable Authentication Module (PAM)](https://en.wikipedia.org/wiki/Pluggable_authentication_module) system originates from Sun Microsystems and provides a mechanism to configure and add modules (shared libraries) to the operating system. Care is needed with configuration changes and _rigorous_ testing to ensure the change operates correctly and matches the desired security policy.

## Administration

### Password policies - lifetime

From page 10 https://www.cybersecuritychallenge.org.uk/app/uploads/2020/08/3.-Linux_Auditing-and-Policies_formatted.pdf the `/etc/login.defs` text file offers some control here using the configuration directives `PASS_MAX_DAYS` and `PASS_MIN_DAYS`. `man login.defs` describes file contents. Here's an example which shows extreme values, effectively disabling the feature:

```
$ egrep '(PASS_MAX_DAYS|PASS_MIN_DAYS)' /etc/login.defs
#	PASS_MAX_DAYS	Maximum number of days a password may be used.
#	PASS_MIN_DAYS	Minimum number of days allowed between password changes.
PASS_MAX_DAYS	99999
PASS_MIN_DAYS	0
```

Many but not all Unix configuration files use the `#` (hash also know as [pound sign](https://en.wikipedia.org/wiki/Number_sign) in the US and infrequently as octothorpe) character to indicate comments.


### Password policies - complexity

Page 11-13 in https://www.cybersecuritychallenge.org.uk/app/uploads/2020/08/3.-Linux_Auditing-and-Policies_formatted.pdf

TODO - add more detail.

### Password policies - lockout

Page 14 in https://www.cybersecuritychallenge.org.uk/app/uploads/2020/08/3.-Linux_Auditing-and-Policies_formatted.pdf

TODO - add more detail

### Per-account settings

These are _not policies_ but some parameters can be set per account with the `passwd` command which is more often used for changing passwords. `sudo` will be required to change other accounts where it can be used to set a new password without knowledge of the current one. Two excerpts from `man passwd`:

>        -e, --expire
>           Immediately expire an account's password. This in effect can force
>           a user to change his/her password at the user's next login.

>        -l, --lock
>           Lock the password of the named account. This option disables a
>           password by changing it to a value which matches no possible
>           encrypted value (it adds a ´!´ at the beginning of the password).
>
>           Note that this does not disable the account. The user may still be
>           able to login using another authentication token (e.g. an SSH key).
>           To disable the account, administrators should use usermod
>           --expiredate 1 (this set the account's expire date to Jan 2, 1970).

>           Users with a locked password are not allowed to change their
>           password.

There are manual entries for both the local `passwd` file (`/etc/passwd`) and the command `passwd`. `man -a passwd` will show all the manual entries in sequence for ambiguous cases like this.

## Further Examples and Reading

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

### Sudo configuration

The sudo command is typically configured by `/etc/sudoers` file. Here's an example of one showing the unix groups who can run certain commands.

```
$ sudo grep '^%' /etc/sudoers
%admin ALL=(ALL) ALL
%sudo	ALL=(ALL:ALL) ALL
```

In this case this is a little sloppy because the `admin` group does not exist:

```
$ getent group sudo
sudo:x:27:marwallace,miawallace
$ getent group admin
$ echo $?
2
$ getent group admin || echo missing
missing
$ getent group admin || echo missing >&2  # send to standard error
missing
```

The `getent` command returns nothing if the group is missing but it does set an exit code which can be inspected or tested for non-zero using the bourne shell's `||` operator. Unix programs return an integer with `0` being used to indicate success. Other values indicate some type of failure which varies per command and is often documented in the manual page. Here is the **EXIT STATUS** section from `man getent`:

```
EXIT STATUS
       One of the following exit values can be returned by getent:

          0         Command completed successfully.

          1         Missing arguments, or database unknown.

          2         One or more supplied key could not be found in the database.

          3         Enumeration not supported on this database.
```
