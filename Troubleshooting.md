### How to use multiple SSH keys

1. Create ssh keys as you wish, with or without passphrase
1. Create a file called `config` in your `~/.ssh` directory
1. Insert entries to the `config` file with the hosts and keys you wish to use, e.g.

    ```
    Host localhost
            Hostname localhost
            User YOUR_USER_NAME
            IdentityFile ~/.ssh/ubuntu_key
    ```
