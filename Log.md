# Log 

> **API for Logger R4.2+** [Here](https://github.com/fraxken/perluim/wiki/Log-R4.2-API)

Log class is able to reproduce the original nimLog behavior. But my log system it's a lot better if you want a good trace in time (without crossing all logs).

```perl
use perluim::log;
use perluim::main;

my $time = time();
my $Console;
$Console = new perluim::log('test_probe.log',3,80000,'no');
$Console->print('test_probe started!',3);

# Do the job here !

# Close the log!
$Console->finalTime($time);
$Console->copyTo('output');
```

> R3.0 Is now including Auto-flush.

## Loglevel

| Level | Header |
| --- | --- | 
| 0 | Critical |
| 1 | Error |
| 2 | Warning |
| 3 | Info |
| 4 | Debug |
| 5 | Empty |
| 6 | Success |

## Constructor 

The log constructor take four argument : 

- **Log name** : The name of the log.
- **Log level** : The level of the log.
- **Log size** : The maximum size of the log (put 0 if you want no maximum logsize). 
- **Log rewrite** : Rewrite configuration on startup. (Put no if you want nimLog behavior with log size).

## API 

### setLevel(level: number) 

Reconfigure / set loglevel 
```perl
$Console->setLevel($CFG->{setup}->{loglevel});
```

---

### close()

Close logfile.

---

### print(message: string,level?: number)

```perl
$Console->print('Hello world!',3);
$Console->print('Critical error!',0);
```

---

### dateLog() 

Return CA UIM formatted date!

Exemple : `Nov 22 09:58:06`

---

### cleanDirectory(path: string,maxAge: number) 

Clean directories when the time is outdated. 

> maxAge is second

```perl 
$Console->cleanDirectory('output',4000); 
```

---

### finalTime(timer: timer) 

Print the final execution time.

```perl
my $ScriptExecutionTime = time(); 
# Script here 
$Console->finalTime($ScriptExecutionTime);
```

return something like that `Final execution time = 0.00 second(s) [0.00 minutes]!`

---

### copyTo(directoryPath: string) 

Copy the logfile to a another destination ! 

> Warning copyTo method close the log file.

```perl
my $ExecutionDate = $SDK->getDate();
$SDK->createDirectory("output/$ExecutionDate");
$Console->copyTo("output/$ExecutionDate");
```

---