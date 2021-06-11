# Lab 14: Puppet Reporting

In this lab, We are going to understand and configure Puppet Reporting.

- Execute `puppet agent -t` command and see the reports in store dir:
`/opt/puppetlabs/server/data/puppetserver/reports`
- Check on Agent if Logs Report is `enable`.
- Now Make the updates in `puppet.conf` file and restart the puppet service.
- Again run `puppet agent -t` and check `/opt/puppetlabs/server/data/puppetserver/reports` directory if new log file is getting genrated and also observe the changes if there are any.

## Instructions to perform this Lab

### Execute `puppet agent -t` command and see the reports in store dir: `/opt/puppetlabs/server/data/puppetserver/reports` 

Execute `puppet agent -t` command on Agent Machine.

```bash
sudo puppet agent -t
```

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/8.png)

Now Go to the Master/Main Server Machine and check `/opt/puppetlabs/server/data/puppetserver/reports` directory.

```bash
cd /opt/puppetlabs/server/data/puppetserver/reports
```

You will one Directory with your agent machine name, Go inside it and you will see a lot of YAMLs with the log files.

```bash
cd <Agent-Alias-Name>
cat <Latest-LogFile.yaml>
```

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/9.png)


### Check on Agent if Logs Report is `enable`.

To check this you simply need to run below command on `Agent Machine` and value should be `true` if you want to send logs.

```bash
puppet config print report
```
![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/10.png)

### Now Make the updates in `puppet.conf` file and restart the puppet service.

Now we can add How we want to store the logs by updating `puppet.conf` file.

```bash
cd /etc/puppet
```
```bash
sudo vim puppet.conf
```
And add below lines:

```bash
[main]
reports = log

[agent]
report = true
```
Save and come out of file. And restart the puppet service.

```bash
sudo systemctl restart puppet.service
```

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/11.png)

### Again run `puppet agent -t` and check `/opt/puppetlabs/server/data/puppetserver/reports` directory if new log file is getting genrated and also observe the changes if there are any.

Again run the the below command and check on Agent Machine and check if logs file is being added or not on Master Machine.

**On Slave/Agent Server**
```bash
sudo puppet agent -t
```

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/13.png)

**On Master/Main Server**

```bash
cd /opt/puppetlabs/server/data/puppetserver/reports
```
```bash
cd <Agent-Alias-Name>
```
```bash
cat <Latest-LogFile.yaml>
```

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/12.png)


# Thank You
