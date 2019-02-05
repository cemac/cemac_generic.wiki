:construction:  Test Case, in working progress :construction: 

## Goal: **Develop CEMAC practice for storing sensitive information on public repositories**

## Description:

For many repositories, the code is open source some key information such as a password or API key is not to be made public. It would be useful to store this information securely on git, for jupyterhub_on_azure documentation, I highlight some security flaws that should be addressed in the future - not super critical information but not sensible to highlight to the world. This is a perfect case study for trying out [git-crypt](https://github.com/AGWA/git-crypt). Encrypts using GPG keys - i.e. can generate a CEMAC key shared between all CEMAC staff so we can version control and store the sensitive files on the repository. 

## Requirements:

* git (standard on Leeds Centos)
* opensssl (standard on Leeds Centos)
* gpg (standard on Leeds Centos)

## Installation (UNIX):

See [documentation](https://github.com/AGWA/git-crypt/blob/master/INSTALL.md) for other platforms.

Very simple install 

```bash
git clone  https://github.com/AGWA/git-crypt.git
make
make install PREFIX=~/Software/LocalInstall
```

## Implementation:

1. Initialise
 ```bash
 cd repo
 git-crypt init
 ```
2. Create a .gitattributes file. An example is in this repository
```bash
*.key filter=git-crypt diff=git-crypt
```
3. Create keys
 ```bash
 gpg --gen-key
 ```
 * Select RSA and RSA (default), 4096 bits, doesnt expire, name and email, (o)kay
 * I created a key for myself and a cemac key to share
4. Add users to git crypt
 `git-crypt add-gpg-user USER_ID`
  e.g.
  `git-crypt add-gpg-user cemac@leeds.ac.uk`
5. Add and commit the file. Push to git.
  * see [secret.key](https://github.com/cemac/cemac_generic/blob/master/secret.key)
  * You can not view the file on git hub.
6. Cemac staff obtain the cemac-key from cemachelen
7. Run `git-crypt unlock` to access the file when cloning. 

**NB: Only works through command line not through things like atom**

<hr> 

## Sharing keys:

Export cemac keys
`gpg --export-secret-key -a "CEMAC" > cemac_private.key`
`gpg --export -a "CEMAC" > cemac_public.key`

Hand over the public and private keys...

`gpg --import cemac_public.key`
`gpg --allow-secret-key-import --import cemac_private.key`

delete the `cemac_private.key` once  `gpg --list-secret-keys` shows the cemac key safely in your gpg secring
 
<hr> 

## Summary:

This seems like a suitable simple solution to keys and secrets being scattered across individual files spaces.

## Alternative:

1. Encrypt keys with the cemac staffs public key before sharing.
2. Add users individually with git-crypt i.e. we all store each other's public keys and add those users - could be annoying to remember to add everyone. 
3. Simply encrypt with a cemac public key so secret files simply read ---begin pgp message  kakjfshdkfhwrupg --end pgp message.  *Personal thoughts are that, that is less user friendly*.