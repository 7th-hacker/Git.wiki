# How to Set SSH Key for Git in CentOS

[Reference](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

If you don't want to reenter your passphrase every time you use your SSH key, you can add your key to the SSH agent, which manages your SSH keys and remembers your passphrase.

## Generating a new SSH key

1. Open Terminal.
1. Paste the text below, substituting in your GitHub email address.

                               $ ssh-keygen -t rsa -b 4096 -C "shreyansh.pandey@nullshastra.com"## ## 
1. When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.
1. At the prompt, type a secure passphrase. 

## What is passphrase ?

You can secure your SSH keys and configure an authentication agent so that you won't have to reenter your passphrase every time you use your SSH keys.
With SSH keys, if someone gains access to your computer, they also gain access to every system that uses that key. To add an extra layer of security, you can add a passphrase to your SSH key. You can use ssh-agent to securely save your passphrase so you don't have to reenter it.

### Adding | changing a passphrase

You can change the passphrase for an existing private key without regenerating the keypair by typing the following command(If your key already has a passphrase, you will be prompted to enter it before you can change to a new passphrase.):

                                                     $ ssh-keygen -p


## Adding your SSH key to the ssh-agent

1. Start the ssh-agent in the background.

                                                    eval "$(ssh-agent -s)"

1. Add your SSH private key to the ssh-agent. 

If you created your key with a different name, or if you are adding an existing key that has a different name, replace id_rsa in the command with the name of your private key file.

                                                     ssh-add ~/.ssh/id_rsa

## Adding a new SSH key to your GitHub account

To configure your GitHub account to use your new (or existing) SSH key, you'll also need to add it to your GitHub account. Before adding a new SSH key to your GitHub account, you should have:
* Checked for existing SSH keys
* Generated a new SSH key and added it to the ssh-agent
After adding a new SSH key to your GitHub account, you can reconfigure any local repositories to use SSH.

1. Copy the SSH key to your clipboard.
(If your SSH key file has a different name than the example code, modify the filename to match your current setup. When copying your key, don't add any newlines or whitespace.)
**Copies the contents of the id_rsa.pub file to your clipboard** - you can locate the hidden .ssh folder, open the file in your favorite text editor, and copy it to your clipboard.

1. n the upper-right corner of any page, click your profile photo, then click Settings. 
1. In the user settings sidebar, click SSH and GPG keys.
1. Click New SSH key or Add SSH key. 
1. In the "Title" field, add a descriptive label for the new key. For example, if you're using a personal Mac, you might call this key "Personal MacBook Air".
1. Paste your key into the "Key" field. 
1. Click Add SSH key. 
1. If prompted, confirm your GitHub password. 

### Checking for existing SSH keys

Before you generate an SSH key, you can check to see if you have any existing SSH keys.
1. Open Terminal.
1. Enter command to see if existing SSH keys are present:

                                                      ls -al ~/.ssh

1. Check the directory listing to see if you already have a public SSH key.
1. By default, the filenames of the public keys are one of the following:

* id_dsa.pub
* id_ecdsa.pub
* id_ed25519.pub
* id_rsa.pub

### Testing your SSH connection
When you test your connection, you'll need to authenticate this action using your password, which is the SSH key passphrase you created earlier. 

1. Open Terminal.
1. Enter the following:

                                                  ssh -T git@github.com

## About SSH

Using the SSH protocol, you can connect and authenticate to remote servers and services. With SSH keys, you can connect to GitHub without supplying your username or password at each visit.