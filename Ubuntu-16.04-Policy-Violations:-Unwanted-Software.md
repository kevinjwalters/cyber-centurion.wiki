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
A policy is likely to prohibit software which is not required for the role of a typical user -
"hacking tools" are a good example of this.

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

## Further Examples and Reading

