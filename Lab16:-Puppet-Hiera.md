# Lab 16: Puppet Hiera

In this lab, we are going to understand the concept of Hiera.

- Create or copy the existing ntp module created by you for hiera.
- Remove all the parameters and callout $ntp_servers using lookup to copy data in ntp.conf
`$ntp_servers = lookup('ntp_servers')`
- add an ntp_servers key to all levels of your hierarchy (e.g., common, datacenter, and node) and demonstrate that the value of ntp_servers changes, i.e., one set of servers for common machines in your hierarchy, a different set for the east datacenter, and a still different set for a specific machine