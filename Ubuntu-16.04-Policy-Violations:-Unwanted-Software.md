# Ubuntu 16.04 - Policy Violations: Unwanted Software

## Background

An organisation is likely to have a policy on what software can be installed on the computers
it uses. This may vary for different groups of computers depending on the applications that
are intended to run on each group. It is common to have an approval procedure for vetting requests
for new software that will consider factors like licences,
cost including support and maintenance (e.g. patching),
dependencies on other software which may or may not be installed and 
functionality overlap with existing software.
The fine-grain parts of the policy may place additional restrictions on computers running more
security-critical software or more exposed to attack vectors.

The policy is likely to prohibit software which is not required for the role of a typical user.
"Hacking tools" are a good example of this although many of these tools have legitimate use for IT
users for troubleshooting or debugging.

A modern operating system will have a package manager to help managing software installation,
de-installation (removal) and inventory.
Locally installed software on Linux/Unix will tend to end up somewhere under `/usr` in the filesystem
but a user can install files _to any part of the filesystem they can write to_ which can lead to software
being installed elsewhere.
If [operating-system-level virtualisation](https://en.wikipedia.org/wiki/OS-level_virtualization) is used (e.g. [Docker](https://en.wikipedia.org/wiki/Docker_(software))),
further proliferation can occur with software being installed in multiple, isolated containers.

Software which runs as a privileged user warrants extra scrutiny, more so if it offers a service over the network.
The Linux/Unix [setuid or setgid](https://en.wikipedia.org/wiki/Setuid) mechanism may be used to legitimately escalate
the privilege but bugs could also lead to [privilege escalation](https://en.wikipedia.org/wiki/Privilege_escalation) [vulnerabilities](https://en.wikipedia.org/wiki/Vulnerability_(computing)).

## Administration

Debian uses the Advanced Package Tool more commonly known by the three letter abbreviation and command name [apt](https://en.wikipedia.org/wiki/APT_(software)). This can install software including any dependencies.
This in-turn uses the lower-level package manangement tool [dkpg](https://en.wikipedia.org/wiki/Dpkg).

### Installing software

Here is an example of installing the [lynis security auditing tool](https://cisofy.com/lynis/) using `apt`.

TODO - stick lynis example here
TODO - stick lynis example here

Some examples may use `apt-get` which has a [slightly different common-line interface](https://askubuntu.com/questions/445384/what-is-the-difference-between-apt-and-apt-get).

### Removing software

TODO - stick lynis example here
TODO - stick lynis example here

## Contentious Software

Some software below falls into multiple categories.

### Network

* [Wireshark](https://en.wikipedia.org/wiki/Wireshark) (old name Ethereal) - GUI network packet capture (sniffer) with sophisticated features including scripting. An add-on allows USB capture. Package name: `wireshark`.
* [tshark](https://en.wikipedia.org/wiki/Wireshark) (old name Tethereal) - command-line version of Wireshark. Package name: `tshark` or `wireshark-cli`.
* [Tcpdump](https://en.wikipedia.org/wiki/Tcpdump) - older, simple command-line network packet capture. Package name `tcpdump`.
* [Nmap](https://en.wikipedia.org/wiki/Nmap) - popular command-line host and port scanner. Package name `nmap`.
* [Zenmap](https://en.wikipedia.org/wiki/Nmap) - GUI version of `nmap`. Package name `zenmap`.
* [zmap](https://en.wikipedia.org/wiki/ZMap_(software)) - command-line host and port scanner similar to nmap. Package name `zmap`.

### Wi-Fi Network

* [Aircrack-ng](https://en.wikipedia.org/wiki/Aircrack-ng) - Wi-Fi network software suite consisting of a packet capture (sniffer), packet injection and WEP and WPA/WPA2-PSK cracker. Package name: `aircrack-ng`
* [Kismet]() - wireless network and device detector, sniffer, [wardriving](https://en.wikipedia.org/wiki/Wardriving) tool, and Wireless [Intrusion Detection System](https://en.wikipedia.org/wiki/Intrusion_detection_system) (WIDS) framework. Package name: `kismet`.

### Passwords and Hashes

* [John the ripper](https://en.wikipedia.org/wiki/John_the_Ripper) - popular password and hash brute-forcing tool. Package name: `john`.
* [Crack](https://en.wikipedia.org/wiki/Crack_(password_software)) - older password brute-forcing tool. Package name: `crack`.
* [Ophcrack](https://en.wikipedia.org/wiki/Ophcrack) - password cracking tool for [LM Hashes](https://en.wikipedia.org/wiki/LAN_Manager#LM_hash_details) used from Windows. Package name: `ophcrack`.

### Niche

* [pdfcrack](https://sourceforge.net/projects/pdfcrack/) - command line, password recovery tool for PDF files. Package name: `pdfcrack`.

## Further Examples and Reading

### Inspecting software versions

The `uname` command shows the version of Linux/Unix that's running.
The output does not always relate to the version of the distribution - a text file in `/etc` with `release` in the name is used on many Linux distributions for this.

```
EXAMPLE
```

Command-line software often has an option to display the version.

```
EXAMPLE
```

This can also be checked using the package manager.

```
EXAMPLE
```

