# Starter guide 

## Install perl 

This guide has been created to help people to start with perluim Framework. First if you want to use this framework you have to install **PERL package** and **SDK_Perl** on each hubs/robots where you want to manage a perl script/probe.

1. Install Perl package ( V5.14.2 pre-compiled binaries ). 
2. Install SDK_Perl 

These packages are provided by CA Archives (so there are not custom packages but official packages). 

Documentation for SDK Perl can be found [here](http://docs.nimsoft.com/prodhelp/en_US/Monitor/SDK/PerlSDK/index.htm?toc.htm?PerlSDK_5.06_titlepage.html)

> TODO: Add image + links 

## Check directory 

Now in the Nimsoft directory you have two directory named `Perl64` and `perllib`. I only work with Windows so i dont know exactly for Unix system.

> TODO: Add image

## Download the framework and update .pm file

Download the latest release of the framework (from release tab or directly on commits) and udpate each files to put the good path for lib. 

```perl
use lib "D:/apps/Nimsoft/perllib"; # Update with your path
use lib "D:/apps/Nimsoft/Perl64/lib/Win32API"; # Update with your path
```

After that we can start to make our very first script/probe.

## Create your first probe