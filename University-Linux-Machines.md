A web page for dealing with super locked down laptops.

## Installing .rpm software without sudo

1. Download .rpm file
2. Create a file structure

````bash
mkdir -p ~/local/pkg
mkdir -p ~/local/src/<software name>
mkdir -p ~/local/bin
````

3. Extract the .rpm

````bash
cp Downloads/<software name>.rpm ~/local/pkg
cd ~/local/src/<software name>
rpm2cpio ~/local/pkg/<filename>.rpm | cpio -id
````

4. Link libraries (if needed)
5. Find binary and link to ~/local/bin

```bash
ln -sf ~local/src/<softwarename>/usr/bin ~/local/bin
````

6. Add `~/local/bin/` to your path by pasting the following into your `.bashrc`

````bash
for dir in "$HOME/local/bin"; do
  if [ -d "$dir" ]; then
    PATH="$dir:$PATH"
  fi
done
````

7. reload (`source .bashrc`) your `.bashrc` and run your application 
  
### Notes for specific software

* Slack works out the box this way
* Google chrome requires you to link a bunch of libraires that should be found in `/lib64/` or `/usr/lib64` into `~/local/src/chrome/opt/google/chrome/`

*please add to this any further tips*

# Troubleshoting

## TimeErrors

Plug directly into uni network to sync with time servers ( will not work on eduroam or via vpn) 