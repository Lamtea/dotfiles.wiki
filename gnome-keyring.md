# gnome-keyring

## Generate SSH Key

If you haven't SSH Key for GitHub, you should generate it.

See: [Arch Wiki -- SSH Keys](https://wiki.archlinux.org/title/SSH_keys)

See: [GitHub -- Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?tool=cli).

## Setup gcr

```bash
systemctl --user enable gcr-ssh-agent.socket
```

## Add SSH Key

```bash
ssh-add ~/.ssh/<your key name>
ssh-add -L # list ssh keys
```

## for VSCode User

See: [Arch Wiki -- VSCode](<https://wiki.archlinux.org/title/Visual_Studio_Code#Git:_ssh_askpass:_exec(/usr/lib/ssh/ssh-askpass):_No_such_file_or_directory>).

```bash
yay -S seahorse
sudo ln -sf /usr/lib/seahorse/ssh-askpass /usr/lib/ssh/ssh-askpass
```
