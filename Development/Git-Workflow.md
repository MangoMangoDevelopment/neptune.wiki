# Git Set Up

## Initial configuration

Set the name and email that will be attached to all of your commits.

    git config --global user.name "John Doe"
    git config --global user.email johndoe@example.com

Configure git behaviour.

    # Set default pull behavior to git pull--rebase
    git config --global pull.rebase true

    # For Windows line endings
    git config --global core.autocrlf true

## Text editor and merge tools

Git uses Vim and VimDiff as defaults, but you can configure GUI text editors and merge tools if you prefer.  Ask Google how.

### Recommended merge tools

* [Meld](http://meldmerge.org/) (Windows)
* P4Merge (Mac)

#### Meld merge tool set up

Add to your `.gitconfig` file:

    [merge]
        tool = meld
    [mergetool "meld"]
        prompt = false # Optional
        keepTemporaries = false # Optional
        path = C:/Program Files (x86)/Meld/meld/meld.exe
        cmd = '\"/c/Program Files (x86)/Meld/meld/meld.exe\" $PWD/$LOCAL $PWD/$BASE $PWD/$REMOTE --output=$PWD/$MERGED'

# Using Git

## Cloning

Check out your repository for the first time.

    git clone https://github.com/MangoMangoDevelopment/neptune.git

## Pulling

Pull the latest changes, using the **--rebase** flag to maintain the integrity of the git log.  (This ensures that any local changes are appended on top of existing check-ins, rather than inserted into the middle of the log.  Without the **--rebase** flag, the default pull behaviour is to _merge_ resulting in the latter effect.  If you add `git config --global pull.rebase true` to your Git config, you don't have to explicitly use the `--rebase` flag.)

    git checkout master
    git pull --rebase
    git log # Check that you successfully pulled the latest changes

## Developing

Create a local branch to do your development work in.

    git branch MyLocalBranch
    git checkout MyLocalBranch
    # Or:
    git checkout -b MyLocalBranch

Check which files have been changed and need to be added to your commit.

    git status

Add files to your local commit.

    git add location/file.type
    git add another/location/another.file
    git status # Double check that all required files were added
    git commit

Update changed files in your commit using the **--amend** flag.  (Again, this preserves the integrity of the git log by ensuring each check-in is a single commit and saves you the trouble of squashing commits later.)

    git add changed.file
    git commit --amend

## Pushing

First, pull the latest changes from master.

    git checkout master
    git pull --rebase

Rebase your local branch onto the latest changes in master.  Any merge conflicts will need to resolved during rebasing.

    git checkout MyLocalBranch
    git rebase master

Rebase your local changes onto the master branch.

    git checkout master
    git rebase MyLocalBranch

Finally, push your changes.

    git log # Double check you properly rebased
    git push

# Tips

## Aliases

To make Git quicker to use, you can create aliases for commonly used commands.

    git config --global alias.co checkout
    git config --global alias.br branch
    git config --global alias.ci commit
    git config --global alias.st status
    git config --global alias.rb rebase
    git config --global alias.df diff

## Formatted logs

For prettier, easier to read logs, consider the following [configuration](https://www.mediawiki.org/wiki/Git/aliases#lg).

    git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(cyan)<%an>%Creset' --abbrev-commit --date=relative"
    git lg
