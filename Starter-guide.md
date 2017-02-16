# Starter guide 

## 1. Install perl 

This guide has been created to help people to start with perluim Framework. First if you want to use this framework you have to install **PERL package** and **SDK_Perl** on each hubs/robots where you want to manage a perl script/probe.
 
1. Install SDK_Perl ( Download Perl package with it ).
2. Work your probe
3. Create a Nimsoft package ( See articles in link ).

These packages are provided by CA Archives (so there are not custom packages but official packages). 

Documentation for SDK Perl can be found [here](http://docs.nimsoft.com/prodhelp/en_US/Monitor/SDK/PerlSDK/index.htm?toc.htm?PerlSDK_5.06_titlepage.html)

#### Useful link

[Develop a custom Perl probe with this kickstarter - Part 1](https://communities.ca.com/docs/DOC-231172625)

[Perl probe kickstarter (PPK) - Part 2 - Package and distribute](https://communities.ca.com/docs/DOC-231172657)

[Compiling & Installing Perl Modules on Linux](https://communities.ca.com/docs/DOC-231169163)

[SDK Perl Releases Notes](http://docs.nimsoft.com/prodhelp/en_US/Monitor/SDK/PerlSDK/ReleaseNotes/Perl%20SDK-2013%205.05.pdf)

> TODO: Add image + archive links 

## 2. Check directory 

Now in the Nimsoft directory you have two directory named (`perl64` | `perl` ) and `perllib`. 

> TODO: Add image

## 3. Create your first probe sample

```perl
use strict;
use warnings;

# require Nimsoft libs
use lib "D:/apps/Nimsoft/perllib";
use lib "D:/apps/Nimsoft/Perl64/lib/Win32API";
use Nimbus::API;
use Nimbus::CFG;
use Nimbus::PDS;

# require Perluim libs
use perluim::log;
use perluim::main;
use perluim::utils;

my $time = time();

# Create log file
my $Console = new perluim::log('yourprobe.log',6,0,'yes');
$Console->print("yourprobe started at $time!",3);

# Create framework
nimLogin("login","password");
my $Framework = new perluim::main("NMS_Domain");
my $Execution_Date = perluim::utils::getDate();
perluim::utils::createDirectory("output/$Execution_Date");
$Console->cleanDirectory('output',345600); # Clean directory older than 4 days.

sub main {
    # Your script here
}
main();

# Close script!
$Console->finalTime($time);
$Console->copyTo("output/$Execution_Date");
$Console->close();
```

**Documentation on the API can be found [here](https://github.com/fraxken/perluim/wiki)**

## 5. Lib path

Update the lib path on your main perl script.

For windows 

```perl
use lib "D:/apps/Nimsoft/perllib";
use lib "D:/apps/Nimsoft/Perl64/lib/Win32API";
```

For Unix 

```perl
use lib "/opt/nimsoft/perllib";
use lib "/opt/nimsoft/perl/lib";
```

## 6. Exemple : Get hubs name 

```perl
sub main {
    # Your script here
    my ($RC,@Hubs) = $Framework->getArrayHubs();
    if($RC == NIME_OK) {
        foreach my $hub (@Hubs) { # Array of hubs object
            $Console->print($hub->{name});
        }
    }
}
main();
```
