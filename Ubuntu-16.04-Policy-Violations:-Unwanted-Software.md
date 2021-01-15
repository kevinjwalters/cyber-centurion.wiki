# Ubuntu 16.04 - Policy Violations: Unwanted Software

## Background

An organisation should have a policy on what software can be installed on the computers
it uses and administers.
This may vary for different groups of computers depending on the applications that are intended to run on each group.
The fine-grain parts of the policy may place additional restrictions on computers running
security-critical software, ones with a large [attack surface](https://en.wikipedia.org/wiki/Attack_surface)
or those providing Internet facing services.

The policy is likely to prohibit software which is not required for the role of a typical user.
"Hacking tools" are a good example of this although some of these tools have legitimate use within
the IT group. Operations staff and software developers may use some for troubleshooting or debugging
and security staff and auditors may use others.

A modern operating system will have a package manager to help manage local software installation,
de-installation (removal) and inventory.
Locally installed software on Linux/Unix tends to end up somewhere under `/usr` in the filesystem
but a user can install files _to any part of the filesystem they can write to_ which can lead to software
being installed elsewhere.
If [operating-system-level virtualisation](https://en.wikipedia.org/wiki/OS-level_virtualization) is used (e.g. [Docker](https://en.wikipedia.org/wiki/Docker_(software))),
further proliferation can occur with software being installed in 
multiple, isolated containers.

Software which runs as a privileged user warrants extra scrutiny, more so if it offers a service over the network.
The Linux/Unix [setuid or setgid](https://en.wikipedia.org/wiki/Setuid) mechanism may be used to legitimately escalate
the privilege level but bugs can lead to [privilege escalation](https://en.wikipedia.org/wiki/Privilege_escalation) [vulnerabilities](https://en.wikipedia.org/wiki/Vulnerability_(computing)) so this must be used only when absolutely necessary.

It is common to have an approval procedure for vetting requests
for new software that will consider factors like licences,
cost including support and maintenance (e.g. [patching](https://en.wikipedia.org/wiki/Patch_(computing))),
dependencies on other software which may or may not be installed and 
functionality overlap with existing software.
[Denial Of Service (DOS)](https://en.wikipedia.org/wiki/Denial-of-service_attack) attacks are associated with
[malicious actors](https://en.wikipedia.org/wiki/Threat_actor) and typically high loads
but an enforced licence with an expiry date can be just as effective if it is not tracked and 
accidentally expires
causing an [outage](https://en.wikipedia.org/wiki/Downtime) (a loss of [availability](https://en.wikipedia.org/wiki/Information_security#Key_concepts)).

## Administration

Debian uses the Advanced Package Tool more commonly known by the three letter abbreviation and command name [apt](https://en.wikipedia.org/wiki/APT_(software)). This can install software including any dependencies.
This in-turn uses the lower-level package management tool [dkpg](https://en.wikipedia.org/wiki/Dpkg).

**Warning**: `apt` and `apt-get` use a confusing and at times risky mix of [filename globbing](https://en.wikipedia.org/wiki/Glob_(programming)) and [regular expression](https://en.wikipedia.org/wiki/Regular_expression). Be very careful if attempting to specify multiple packages using `*`, `?`, `[]` or `|` for removal operations, particularly with the `-y` option which disables interactive prompts.

### Installing Software

Here is an example of installing the [lynis security auditing tool](https://cisofy.com/lynis/) for Linux/Unix/macOS using `apt`. The dependencies are inspected and any other packages which are needed and not present are installed too.

```
$ sudo apt install lynis
[sudo] password for kjw: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libblas-common libblas3 lua-lpeg python-bs4 python-chardet python-html5lib
  python-lxml python-pkg-resources python-six
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  menu
Suggested packages:
  menu-l10n gksu | kde-runtime | ktsuss
The following NEW packages will be installed:
  lynis menu
0 upgraded, 2 newly installed, 0 to remove and 424 not upgraded.
Need to get 485 kB of archives.
After this operation, 2,405 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://us.archive.ubuntu.com/ubuntu xenial/universe i386 lynis all 2.1.1-1 [129 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu xenial-updates/universe i386 menu i386 2.1.47ubuntu1.16.04.1 [356 kB]
Fetched 485 kB in 1s (450 kB/s)
Selecting previously unselected package lynis.
(Reading database ... 177512 files and directories currently installed.)
Preparing to unpack .../archives/lynis_2.1.1-1_all.deb ...
Unpacking lynis (2.1.1-1) ...
Selecting previously unselected package menu.
Preparing to unpack .../menu_2.1.47ubuntu1.16.04.1_i386.deb ...
Unpacking menu (2.1.47ubuntu1.16.04.1) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for gnome-menus (3.13.3-6ubuntu3.1) ...
Processing triggers for desktop-file-utils (0.22-1ubuntu5.2) ...
Processing triggers for bamfdaemon (0.5.3~bzr0+16.04.20180209-0ubuntu1) ...
Rebuilding /usr/share/applications/bamf-2.index...
Processing triggers for mime-support (3.59ubuntu1) ...
Processing triggers for install-info (6.1.0.dfsg.1-5) ...
Processing triggers for doc-base (0.10.7) ...
Processing 1 added doc-base file...
Setting up lynis (2.1.1-1) ...
Setting up menu (2.1.47ubuntu1.16.04.1) ...
Processing triggers for menu (2.1.47ubuntu1.16.04.1) ...
```

Some examples may use `apt-get` which has a [slightly different common-line interface](https://askubuntu.com/questions/445384/what-is-the-difference-between-apt-and-apt-get).

### Removing Software

`apt remove` can be used to remove one or more packages.

```
$ sudo apt remove lynis
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libblas-common libblas3 lua-lpeg menu python-bs4 python-chardet python-html5lib python-lxml
  python-pkg-resources python-six
Use 'sudo apt autoremove' to remove them.
The following packages will be REMOVED:
  lynis
0 upgraded, 0 newly installed, 1 to remove and 424 not upgraded.
After this operation, 957 kB disk space will be freed.
Do you want to continue? [Y/n] y
(Reading database ... 177783 files and directories currently installed.)
Removing lynis (2.1.1-1) ...
Processing triggers for gnome-menus (3.13.3-6ubuntu3.1) ...
Processing triggers for desktop-file-utils (0.22-1ubuntu5.2) ...
Processing triggers for bamfdaemon (0.5.3~bzr0+16.04.20180209-0ubuntu1) ...
Rebuilding /usr/share/applications/bamf-2.index...
Processing triggers for mime-support (3.59ubuntu1) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for menu (2.1.47ubuntu1.16.04.1) ...
```

The output is unusually verbose for a unix command and offers the tip that `apt autoremove` will remove the dependencies too.
The dependency analysis does not extend to usage on the machine.
Users or software not installed using `apt` may still be using those packages.

If there is any configuration associated with the software it can be removed with `apt purge`.

```
$ sudo apt purge lynis
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libblas-common libblas3 lua-lpeg menu python-bs4 python-chardet python-html5lib python-lxml
  python-pkg-resources python-six
Use 'sudo apt autoremove' to remove them.
The following packages will be REMOVED:
  lynis*
0 upgraded, 0 newly installed, 1 to remove and 424 not upgraded.
After this operation, 0 B of additional disk space will be used.
Do you want to continue? [Y/n] y
(Reading database ... 177703 files and directories currently installed.)
Removing lynis (2.1.1-1) ...
Purging configuration files for lynis (2.1.1-1) ...
Processing triggers for menu (2.1.47ubuntu1.16.04.1) ...
```

### Listing Installed Software

`apt` can list all of the packages but this is likely to be thousands of lines long.
This operation can be performed by any user, hence the absence of use of `sudo`. 

```
$ apt list --installed > /tmp/all-software.txt  # redirect the voluminous output to a file

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

$ wc -l /tmp/all-software.txt  # count the number of lines
1764 /tmp/all-software.txt

$ head /tmp/all-software.txt  # inspect first ten lines
Listing...
a11y-profile-manager-indicator/xenial,now 0.1.10-0ubuntu3 i386 [installed]
account-plugin-facebook/xenial,now 0.12+16.04.20160126-0ubuntu1 all [installed]
account-plugin-flickr/xenial,now 0.12+16.04.20160126-0ubuntu1 all [installed]
account-plugin-google/xenial,now 0.12+16.04.20160126-0ubuntu1 all [installed]
accountsservice/now 0.6.40-2ubuntu11.3 i386 [installed,upgradable to: 0.6.40-2ubuntu11.6]
acl/xenial,now 2.2.52-3 i386 [installed]
acpi-support/xenial,now 0.142 i386 [installed]
acpid/xenial,now 1:2.0.26-1ubuntu2 i386 [installed]
activity-log-manager/xenial-updates,now 0.9.7-0ubuntu23.16.04.1 i386 [installed]
```

The `apt list` sub-command can also be used with [filename globs](https://en.wikipedia.org/wiki/Glob_(programming)) and multiple names to look for several packages at once, this example looks for `zmap`, `nmap` and `zenmap` which are all installed, the single quotes are important:

```
$ apt list '[zn]map' zenmap --installed
Listing... Done
nmap/xenial,now 7.01-2ubuntu2 i386 [installed]
zenmap/xenial,now 7.01-2ubuntu2 all [installed]
zmap/xenial,now 2.1.1-2 i386 [installed]
```

If the file glob of `'*map'` is used it is highly likely to return a few unrelated packages,
the example below includes `gucharmap` ([GNOME Character Map](https://en.wikipedia.org/wiki/GNOME_Character_Map) - a desktop tool to show and select Unicode characters):

```
$ apt list '*map' --installed
Listing... Done
gucharmap/xenial,now 1:3.18.2-1ubuntu1 i386 [installed]
nmap/xenial,now 7.01-2ubuntu2 i386 [installed]
python-nmap/xenial,now 0.5.0-1-1 all [installed]
python3-nmap/xenial,now 0.5.0-1-1 all [installed]
zenmap/xenial,now 7.01-2ubuntu2 all [installed]
zmap/xenial,now 2.1.1-2 i386 [installed]
```

### Removing Software and Dependencies

The file glob `*crack*` will also find relatively harmless libraries which may be used to for password quality
checks to _improve_ security, for example `libcrack2` and `cracklib-runtime` packages:

```
$ apt list '*crack*' --installed
Listing... Done
crack/xenial,now 5.0a-9.3 i386 [installed]
crack-common/xenial,now 5.0a-9.3 all [installed,automatic]
cracklib-runtime/xenial-updates,now 2.9.2-1ubuntu1 i386 [installed]
libcrack2/xenial-updates,now 2.9.2-1ubuntu1 i386 [installed]
```

Using `apt autoremove` to remove the [Crack program](https://en.wikipedia.org/wiki/Crack_(password_software)) and its dependencies, the libraries can be seen to remain afterwards:

```
$ apt autoremove crack
E: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)
E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), are you root?
$ sudo apt autoremove crack
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages will be REMOVED:
  crack crack-common menu netcat-traditional
0 upgraded, 0 newly installed, 4 to remove and 424 not upgraded.
After this operation, 9,313 kB disk space will be freed.
Do you want to continue? [Y/n] y
(Reading database ... 179164 files and directories currently installed.)
Removing crack (5.0a-9.3) ...
Removing crack-common (5.0a-9.3) ...
Removing menu (2.1.47ubuntu1.16.04.1) ...
Removing netcat-traditional (1.10-41) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for doc-base (0.10.7) ...
Processing 3 removed doc-base files...
Processing triggers for install-info (6.1.0.dfsg.1-5) ...

$ apt list '*crack*' --installed
Listing... Done
cracklib-runtime/xenial-updates,now 2.9.2-1ubuntu1 i386 [installed]
libcrack2/xenial-updates,now 2.9.2-1ubuntu1 i386 [installed]
```


## Contentious Software

Each piece of software below is put into a broad category but some fall into multiple categories.

### Network

* [Wireshark](https://en.wikipedia.org/wiki/Wireshark) (old name Ethereal) - GUI network packet capture (sniffer) with sophisticated features including scripting. An add-on allows USB capture. Package name: `wireshark`.
* [tshark](https://en.wikipedia.org/wiki/Wireshark) (old name Tethereal) - command-line version of Wireshark. Package name: `tshark` or `wireshark-cli`.
* [Tcpdump](https://en.wikipedia.org/wiki/Tcpdump) - older, simple command-line network packet capture. Package name `tcpdump`.
* [Nmap](https://en.wikipedia.org/wiki/Nmap) - popular command-line host and port scanner. Package name `nmap`.
* [Zenmap](https://en.wikipedia.org/wiki/Nmap) - GUI version of `nmap`. Package name `zenmap`.
* [ZMap](https://en.wikipedia.org/wiki/ZMap_(software)) - command-line host and port scanner similar to nmap. Package name `zmap`.

### Wi-Fi Network

* [Aircrack-ng](https://en.wikipedia.org/wiki/Aircrack-ng) - Wi-Fi network software suite consisting of a packet capture (sniffer), packet injection and WEP and WPA/WPA2-PSK cracker. Package name: `aircrack-ng`
* [Kismet](https://en.wikipedia.org/wiki/Kismet_(software)) - wireless network and device detector, sniffer, [wardriving](https://en.wikipedia.org/wiki/Wardriving) tool, and Wireless [Intrusion Detection System](https://en.wikipedia.org/wiki/Intrusion_detection_system) (WIDS) framework. Package name: `kismet`.

### Passwords and Hashes

* [John the ripper](https://en.wikipedia.org/wiki/John_the_Ripper) - popular password and hash brute-forcing tool. Package name: `john`.
* [Crack](https://en.wikipedia.org/wiki/Crack_(password_software)) - older password brute-forcing tool. Package name: `crack`.
* [Ophcrack](https://en.wikipedia.org/wiki/Ophcrack) - brute-forcing tool for [LM Hashes](https://en.wikipedia.org/wiki/LAN_Manager#LM_hash_details) used from Windows. Package name: `ophcrack`.
* [Hydra](https://en.wikipedia.org/wiki/Hydra_(software)) - network login brute-forcing. Package name `hydra`.
* [Truecrack](https://tools.kali.org/password-attacks/truecrack) - a brute-forcing tool for [TrueCrypt](https://en.wikipedia.org/wiki/TrueCrypt) volumes. Package name: `truecrack`.

### Vulnerability Scanners

* [Lynis](https://en.wikipedia.org/wiki/Lynis) - a useful audit tool which runs locally and checks many things. Package name: `lynis`
* [Nessus](https://en.wikipedia.org/wiki/Nessus_(software))
* [Nikto](https://en.wikipedia.org/wiki/Nikto_(vulnerability_scanner))

### File Sharing

[BitTorrent](https://en.wikipedia.org/wiki/BitTorrent) is protocol for efficient peer-to-peer file sharing.
It is often used for sharing copyright material and other illicit files.

* [FrostWire](https://en.wikipedia.org/wiki/FrostWire) - a BitTorrent client. Package name: `frostwire`.
* [Vuze](https://en.wikipedia.org/wiki/Vuze) - a BitTorrent client. Package name: `vuze`.

### General Utilities

 * [Netcat](https://en.wikipedia.org/wiki/Netcat) - useful command-line tool for sending or receiving data over TCP or UDP, called both `netcat` and `nc`. This harmless sounding tool is sometimes abused by [exploits](https://en.wikipedia.org/wiki/Exploit_(computer_security)) to provide remote access across network. Package name: 'netcat`, also `netcat-openbsd` or `netcat-traditional`.

### Niche

* [pdfcrack](https://sourceforge.net/projects/pdfcrack/) - command line, password recovery tool for PDF files. Package name: `pdfcrack`.

### Games

**TODO** - LIST A FEW.

### Media Systems

**TODO** - LIST A FEW.

### Software using Cleartext Protocols

**TODO** - LIST A FEW.


## Further Examples and Reading

### Inspecting software versions

The `uname` command shows the version of Linux/Unix that's running.
The output of `uname` does not always relate to the version of the distribution - a text file in `/etc` with `release` in the name is used on many Linux distributions for this.

```
$ uname -a
Linux ubuntu 4.15.0-45-generic #48~16.04.1-Ubuntu SMP Tue Jan 29 18:03:19 UTC 2019 i686 athlon i686 GNU/Linux

$ cat /etc/lsb-release 
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=16.04
DISTRIB_CODENAME=xenial
DISTRIB_DESCRIPTION="Ubuntu 16.04.6 LTS"
```

Command-line software often has an option to display the version.

```
$ apt --version
apt 1.2.29 (i386)

$ dpkg --version
Debian 'dpkg' package management program version 1.18.4 (i386).
This is free software; see the GNU General Public License version 2 or
later for copying conditions. There is NO warranty.
```

This can also be checked using the package manager without having to execute the command(s).
It will rarely match when there are multiple commands bundled into a package but in this case they are the same.

```
$ apt list apt dpkg --installed
Listing... Done
apt/now 1.2.29ubuntu0.1 i386 [installed,upgradable to: 1.2.32ubuntu0.2]
dpkg/now 1.18.4ubuntu1.5 i386 [installed,upgradable to: 1.18.4ubuntu1.6]
```
