# Starter guide 

## 1. Install perl 

This guide has been created to help people to start with perluim Framework. First if you want to use this framework you have to install **SDK_Perl** on each hubs/robots where you want to manage a perl script/probe. Dont forget to download all perl packages if you are on a UNIX system (like Perl_LINUX_23_64 etc..) 

1. Install SDK_Perl.
2. See step 2 of this starter guide.
3. Work your probe
4. Create a Nimsoft package ( See articles in link ).

These packages are provided by CA Archives (so there are not customs packages but official packages). 

Documentation for SDK Perl can be found [here](http://docs.nimsoft.com/prodhelp/en_US/Monitor/SDK/PerlSDK/index.htm?toc.htm?PerlSDK_5.06_titlepage.html)

#### Useful link

[Perl probe kickstarter - Part 1 - Develop a custom Perl probe](https://communities.ca.com/docs/DOC-231172625)

[Perl probe kickstarter - Part 2 - Package and distribute](https://communities.ca.com/docs/DOC-231172657)

[Perl probe kickstarter - Part 3 - Code, debug and deploy](https://communities.ca.com/docs/DOC-231172784)

[Compiling & Installing Perl Modules on Linux](https://communities.ca.com/docs/DOC-231169163)

[SDK Perl Releases Notes](http://docs.nimsoft.com/prodhelp/en_US/Monitor/SDK/PerlSDK/ReleaseNotes/Perl%20SDK-2013%205.05.pdf)

## 2. Check directory & env variables

Now in the Nimsoft directory you have two directory named (`perl64` | `perl` ) and `perllib`. Check your robot environment variables to find PERL5LIB variable.

## 3. Create your first probe sample

```perl
use strict;
use warnings;
use lib "D:/apps/Nimsoft/perllib";
use lib "D:/apps/Nimsoft/Perl64/lib/Win32API";
use Nimbus::API;
use Nimbus::CFG;
use Nimbus::PDS;
use perluim::logger;
use perluim::main;
use perluim::utils;

my $time = time();
my ($Console,$Framework,$Execution_Date);

# Create log file
my $Logger = new perluim::logger({
    file => "$probeName.log",
    level => 6
});
$Logger->log(3,"$probeName started at $time!");
$Console->cleanDirectory('output',345600); # Clean directory older than 4 days.

# Read configuration file 
my $CFG                 = Nimbus::CFG->new("yourprobe.cfg");
my $Domain              = $CFG->{"setup"}->{"domain"};
my $Login               = $CFG->{"setup"}->{"login"};
my $Password            = $CFG->{"setup"}->{"password"};

# Create framework
nimLogin("$Login","$Password") if defined($Login) && defined($Password);
$Framework      = new perluim::main("$Domain");
$Execution_Date = perluim::utils::getDate();
perluim::utils::createDirectory("output/$Execution_Date");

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

## 5. Lib paths

Update the lib paths on your main perl script.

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

## 6. Examples 

#### Get hubs name 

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
