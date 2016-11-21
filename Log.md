# Log 

```perl
use perluim::log;
use perluim::main;

my $time = time();
my $Console;
$Console = new perluim::log('test_probe.log',3);
$Console->print('test_probe started!',3);

# Do the job here !

# Close the log!
$Console->finalTime($time);
$Console->copyTo('output');
$Console->close();
```

# State 

```perl
our %WarnState = (
	0 => "[CRITICAL]",
	1 => "[ERROR]   ",
	2 => "[WARNING] ",
	3 => "[INFO]    ",
	4 => "[DEBUG]   ",
	5 => "          "
);
```

# API 

#### setLevel(level: number) 

Reconfigure / set loglevel 

#### close()

Close logfile

#### print(message: string,level: number)

```perl
$Console->print('Hello world!',3);
$Console->print('Critical error!',1);
```

#### dateLog() 

Return CA UIM formatted date!

#### cleanDirectory(path: string,maxAge: number) 

maxAge is second.

#### finalTime(timer: timer) 

Echo final time

#### copyTo(directoryPath: string) 

Copy the logfile to a another destination !