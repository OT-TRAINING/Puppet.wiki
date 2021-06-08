# Lab 09: Conditionals & Functions

## In this lab, we are going to learn the concepts of Conditionals and Functions.

- Create a condition if the OS family is Debian and Ubuntu and Add Fail Conditions.
- Create a conditional Logic to install apache2 on Ubuntu and httpd on CentOS.
- Also Slit a string using the Split Function. Split your Full Name.

### Create a condition if the OS family is Debian and Ubuntu and add fail conditions.

- Add Condition to your `site.pp` file.
```bash
if $::osfamily == 'Ubuntu' {
    notify { "Hello Ubuntu": }
}
elsif $::osfamily == 'Debian' {
    notify { "Hello Debian": }
}
else {
    fail()
}
```

### Create a conditional logic to install apache2 on Ubuntu and HTTPD on CentOS.

- Take task1 Code as reference and here you can use package resource installing packages specific to family.

### Also Slit a string using the Split Function. Split your Full Name.

- Puppet Apply below Script:

```bash
$string     = 'OpsTree_User'
$array_var2 = split($string, '[_]')
notify { "$string splits to $array_var2": }
```

# Thank You
 