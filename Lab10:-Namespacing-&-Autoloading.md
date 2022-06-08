# Lab10: Namespacing & Autoloading

## In this lab, we are going to learn about the concept of Namespacing & Autoloading.

- Create a class to install Nginx.
- Create a class to configure an HTML Page with content `"Namespace Example"`.
- Create another class to restart the Nginx Service.
- Use Namespacing to create a wrapper class and include it.

## Generate a module using puppet module generate command.

Install pdk(Puppet development kit) on the system.

```bash
wget https://apt.puppetlabs.com/pool/bullseye/puppet-tools/p/pdk/pdk_2.5.0.0-1bullseye_amd64.deb
sudo dpkg -i pdk_2.5.0.0-1bullseye_amd64.deb
sudo apt-get update
```

```bash
pdk new module namespacing
mkdir modules
mv namespacing modules
```
## Create a class to Install Nginx.

- Create modules/namespacing/manifests/installnginx.pp file and write Class inside it
```bash
class namespacing::installnginx {
package { 'nginx':
    ensure => installed,
    }
}
```
## Create Other two Classes in Similar Manner.

## Use Namespacing to create a Wrapper Class and Include it.

- Considering `manifests/init.pp` as Wrapper Class, Insert below Code:
```bash
class namespacing {
    include namespacing::installnginx
    include namespacing::confhtml
    include namespacing::servicestate
    notify { 'greeting':
        message => 'Hello, I am Learning Puppet',
     } 
}
```

- Content of initializing.pp will be like this:-

```pp
include namespacing
```

- Run Module using Command
```bash
sudo /opt/puppetlabs/bin/puppet apply --modulepath=modules/ initializing.pp
```

# Thank You
