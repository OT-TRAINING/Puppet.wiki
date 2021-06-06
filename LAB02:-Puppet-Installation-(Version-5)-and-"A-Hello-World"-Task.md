# Lab 02: Puppet Installation (Version 5) and "A Hello World" Task

## In this lab, we will install and configure Puppet on the system.
- Install puppet5 on the system and verify the version.
- Create a notify task which will print **`Hello I am Learning Puppet`**.

### Part-2: Create a notify task which will print **`Hello, I am Learning Puppet`**.

- Create a file hello.pp
```bash
touch hello.pp
```

- Paste below code
```bash
notify { 'greeting':
      message => 'Hello, I am Learning Puppet',
}
```

- Run using command
```bash
puppet apply hello.pp
```

![](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/hello.jpg)

# Thank You
