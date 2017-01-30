# Utils 

Set of usefull methods.

## Methods 

### doSleep(count: number) 

Sleep the script for `count` second.

---

### strBeginWith(str: string,carac: string)
> Return 1 or 0 (boolean) 

```perl 
if(perluim::utils::strBeginWith('/cmd','/')) {
    $Console->print("This is a command!");
}
```

---

### createDirectory(path: string) 

Create directory. Can create multiple depth directory like `t1/t2/t3` => It will create t1 , t2 and t3 directory.

```perl
perluim::utils::createDirectory("output/$executionTime");
```

--- 

### rndStr(length: number,map: spread array) 

Return a random string of length `x` with A-Z and 0-9 caracters.

```perl
sub nimId {
    my $A = rndStr(10,'A'..'Z',0..9);
    my $B = rndStr(5,0..9);
    return "$A-$B";
}
```

---

### nimId()

Return a alarm nimId.

---

### getDate() 

Return date (now). 

---

### getTerminalInput() 

Ask for terminal input (and return the string value).

```perl
my $input = perluim::utils::getTerminalInput(); 
if($input eq "yes") {
    # ...
}
```

---

### minIndex() 

Return the lower index of ref Array. 

```perl
my @Arr = (1,5,8,3,10);
my $lowerIndex = perluim::utils::minIndex(\@Arr); 
print "$lowerIndex\n"; # Return 1
``` 

---

### generateAlarm(hashRef: hash)

Return a PDS for the callback post_raw of spooler probe.

```perl
my %AlarmObject = (
    severity => $alarm_severity,
    message => "Probe $probe->{name} does'nt respond to the callback $callback'",
    robot => "$robot->{name}",
    domain => "$Domain",
    probe => "robots_checker",
    origin => "$robot->{origin}",
    source => "$robot->{ip}",
    dev_id => "$robot->{device_id}",
    met_id => "$robot->{metric_id}",
    subsystem => $alarm_subsys,
    suppression => "",
    usertag1 => "$robot->{os_user1}",
    usertag2 => "$robot->{os_user2}"
);
my ($PDS,$alarmid) = perluim::utils::generateAlarm('alarm',\%AlarmObject);
my ($rc_alarm,$res) = nimRequest("$robot->{name}",48001,"post_raw",$PDS);
```