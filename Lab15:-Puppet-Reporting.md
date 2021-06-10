# Lab 15: Puppet Reporting

In this lab, we are going to understand and configure Puppet reporting.

- Execute `puppet agent -t` command and see the reports in store dir:
`/opt/puppetlabs/server/data/puppetserver/reports`
- Configure the log as report processor and restart puppet service.
- Again run `puppet agent -t` and check syslog file to see puppet execution logs.

