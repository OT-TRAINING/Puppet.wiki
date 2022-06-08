# Lab 08: Server-Agent, Node Matches & Data Flow

## In this Lab, We are going to understand the concept of Server-Agent, Node Matching, and Data Flow.
- Setup Server-Agent configuration on the 2 instances which have been shared with you.
- Test the agent configuration to check certificate authentication.
- List out all the certificates using the puppet command.
- Execute user module on the newly added agent.
- Create a new module to create a file in /tmp directory.
- Add node matching condition for regex of the node name.

**Bonus Lab:- Create an nginx module and execute it on the remote system.**

### Setup Server-Agent configuration on the 2 instances which have been shared with you.

- Open 8140 port of your instances

### Installing Puppet Server

- Edit `/etc/hosts` file and add Server IPs with DNS you want to provide to the Puppet Master and Client.
```bash    
sudo vim /etc/hosts
```
<p> Add the Server-IPs with DNS Names </p>

```bash
<puppet-master-ip>    ip-172-31-9-151.us-west-2.compute.internal puppet
<puppet-client-ip>    ip-172-31-9-141.us-west-2.compute.internal
```

- Run the below command to enable the repository
```bash
curl -O https://apt.puppetlabs.com/puppet-release-bullseye.deb
sudo dpkg -i puppet-release-bullseye.deb
sudo apt-get update
```

- Install puppet server
```bash
sudo apt-get install puppetserver
```

- Edit the `/etc/default/puppetserver` file and update the below line to configure the memory.

```bash 
sudo vim /etc/default/puppetserver
```

```bash
JAVA_ARGS="-Xms1g -Xmx1g -XX:MaxPermSize=256m"
```
**NOTE: We need to comment out the existing `"JAVA_ARGS"` row before adding the above line.**

- start puppetserver and check the status
```bash
sudo systemctl start puppetserver
sudo systemctl status puppetserver
```

###  Installing the Puppet Agent

- Edit `/etc/hosts` file and add your Server-IP.
```bash
sudo vim /etc/hosts
```
```bash
<puppet-master-ip>   ip-172-31-9-151.us-west-2.compute.internal puppet
```

- Add the following setting in /etc/puppet/puppet.conf and /etc/puppetlabs/puppet/puppet.conf using fqdn value of the server.

```ini
[main]
server = ip-172-31-9-151.us-west-2.compute.internal
```

- Run the below command to Enable Repository
```bash
curl -O https://apt.puppetlabs.com/puppet-release-bullseye.deb
sudo dpkg -i puppet-release-bullseye.deb
sudo apt-get update
```

- Install Puppet Agent
```bash
sudo apt-get install puppet-agent
```

- Start PuppetServer and Check Status
```bash
sudo systemctl start puppet
sudo systemctl enable puppet
```
### Switch to puppet master

- Get Cert List
```bash
sudo /opt/puppetlabs/bin/puppet cert list
```

- Sign Certs
```bash
sudo /opt/puppetlabs/bin/puppet cert sign puppetclient
```

### List out all the certificates using the puppet command
```bash
sudo /opt/puppetlabs/bin/puppet cert sign --all
```

### Create a New Module to create a File in `/tmp` Directory.

- cat /etc/puppetlabs/puppet/puppet.conf and check codedir location
```
 eg. /etc/puppetlabs/code
```

- Edit `/etc/puppetlabs/code/environments/production/manifests/site.pp` File and Add code to add file and install Nginx.
```bash
sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp
```

```bash
file {'/tmp/it_works.txt':                        # resource type file and filename
    ensure  => present,                             # make sure it exists
    mode    => '0644',                              # file permissions
    content => "It works on ",  # Print the eth0 IP fact
}

package { 'nginx':
    ensure => installed,
}
```

- Use below command on your Puppet Agents.
```bash
puppet agent --test
```

- check for Changes on Puppet Agents

### Execute user module on the newly added agent.

- In similar way try to execute your user module as well

### Add node matching condition for regex of the node name
- Add notify in `site.pp` for all nodes starting with `"ip"` and print message `hello`.
```bash
node /ip*/ {
   notify { "Hello": }
}
```

- Again run Puppet Agent --test on Your Agent Server


# Thank You
