# Lab 14: Puppet Forge

In this lab, we are going to understand Puppet forge concepts.

- Go to puppet forge and search for puppetforge/apache module.
- Read the README to understand how it can be used with manifests.
- Install the Apache Version(4.1.0) using puppet install command.
- Verify apache is working from command line.

## Instructions to Perform this Lab

### Go to puppet forge and search for puppetforge/apache module.

First we have to open the below website on our web browser.

```
https://forge.puppet.com/
```
![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/1.png)

Now look for the Apache Module.

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/2.png)

### Read the README to understand how it can be used with manifests.

Look into the README and explore functionality of Apache Module

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/4.png)

### Install the Apache Version(4.1.0) using puppet install command.

Choose the Version to see What all you will be getting in the same version.

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/3.png)

Now It's time to install the Apache Version `4.1.0`, You will get the command in documentation only.

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/5.png)

```bash
puppet module install puppetlabs-apache --version 4.1.0
```

And you will get below output from command that is saying that Apache has been pulled. 

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/6.png)

Visit the location where Apache is pulled and explore what all you have got inside `init.pp` file.

### Verify Apache is working from command line.

Run the below command to check if Apache is working or Not.

```
sudo puppet apply --modulepath=/home/ubuntu/.puppet/etc/code/modules apache/manifesta/<FileName>
```
And check if Apache is running or not.

```bash
netstat -tulpn | grep LISTEN
```

Or Do 
```
curl localhost
```

# Thank You


![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day03/7.png)




