# Lab 11: Scope and Defined Resource Types

## In this lab, we are going to understand concept of Scope and Defined Resource types.

- We are going to create a Class Scope which will notify message for Class Scope and same thing for Node Scope and Local Scope.
- We will create a custom resource type to create a `sshuser` which will create the below things:-
    - SSH user
    - Home Directory
    - SSH Directory
    - Empty Authorize Key File

**Bonus Lab:- Create a define Class for Nginx Configuration, Which will take Port, Path and Domain name as Input and Create a Nginx Config file in `/etc/nginx/sites-enabled/<SomeFile>`.**

## We are going to Create a Class Scope which will notify message for Class Scope and same thing for Node Scope and Local Scope.
```bash
class scope_example {
    $variable = "Hi!"
    notify {"Message from here: $variable":}
    notify {"Node scope: $node_variable Top scope: $top_variable":}
}
# /etc/puppetlabs/code/environments/production/manifests/site.pp
$top_variable = "Available!"
node default {
    $node_variable = "Available!"
    include scope_example
    notify {"Message from node scope: $variable":}
}
    notify {"Message from top scope: $variable":}
```

## We will create a custom resource type to create a `sshuser` which will create the below things:-
   - SSH user
   - Home Directory
   - SSH Directory
   - Empty Authorize Key File

```bash
define users::sshuser (
  $comment
) {
  user { $title:
    ensure   => present,
    name     => $title,
    comment  => $comment,
    home     => "/home/${title}",
  }
file { "/home/${title}":
    ensure  => directory,
    owner   => $title,
    group   => $gid,
    mode    => '0750',
    require => User[$title],
  }
file { "/home/${title}/.ssh":
    ensure  => directory,
    owner   => $title,
    group   => $gid,
    mode    => '0750',
    require => File["/home/${title}"],
  }
file { "/home/${title}/.ssh/authorized_keys":
    ensure  => file,
    owner   => $title,
    mode    => '0600',
    require => File["/home/${title}/.ssh"],
  }
}

users::sshuser { 'opstree':
    comment => "Created by Puppet",
}         
```

# Thank You

