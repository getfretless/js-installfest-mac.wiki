# Terminal

You'll be using Terminal throughout the setup process. You can find it at `/Applications/Utilities/Terminal.app` or by searching for Terminal in Spotlight.

![Terminal.app](http://davestrus.com/images/terminal.png)

You'll be using Terminal frequently enough that we recommend keeping it in your Dock. 

When you launch Terminal, it will run a UNIX shell called Bash. Bash will present a command prompt, indicated by `$`. In this guide, we'll include the `$` symbol when indicating commands that you should run in Bash. You should not type the `$` symbols themselves into Bash.

# About Git

Git is a distributed version control system. If you have previously installed Xcode and its command-line tools, you may already have Git installed. Find out by entering the following command:

```shell
$ git --version
```

If you see something like `git version 2.3.1`, then you already have Git. If not, skip to the next section to install Homebrew. If you have Git, but the version number is lower than 2.3.1, then your version of Git is out of date. Continue to the next step to install Homebrew.

If your Git version is up-to-date, skip to the Git Configuration section.

# Homebrew

[Homebrew](http://brew.sh) is a package manager for OS X. That is, it manages the installation of certain software—especially UNIX tools—and the installed versions of that software.

Install Homebrew with the following command:

```shell
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Installing Git with Homebrew

If you do not have Git installed at all, or if your version is out of date, run the following command to install the latest version:

```shell
$ brew install git
```

Now check your Git version again.

```shell
$ git --version
```

You should see an up-to-date version number.

The next time a new version of Git is released, just type the following commands:

```shell
$ brew update           # This updates Homebrew so it knows about the latest versions.
$ brew upgrade git      # This upgrades Git itself.
```

# Configuring Git

Next, tell Git what name and email address it should use to sign code that you've authored. Enter the following commands, substituting your actual name and email address:

```shell
$ git config --global user.name "Your Full Name"
$ git config --global user.email "youremailaddress@example.com"
```

### [[Next: NodeJS|03 NodeJS]]