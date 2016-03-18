## Perlbrew

When instantiating the Perlbrew environment, be sure to add this line to your `.profile`

`source ~/perl5/perlbrew/etc/bashrc`

Additionally, run the above `source` command in your current shell (or log out and back in) _prior_ to continuing with the rest of the install.

## Additional packages

If installing from an AWS ubuntu image, also needed are:

    git git-man

Might want to consider these, too:

    Suggested packages:
    git-daemon-run git-daemon-sysvinit git-doc git-el git-email git-gui gitk gitweb git-arch git-bzr git-cvs git-mediawiki git-svn

## cd gcis

Need to `git clone` the project first, naturally.