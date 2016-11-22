# Robot API

# API

#### getInfo()

> Execute get_info callback and add all field to the robot.

```perl
$robot->getInfo();
print $robot{hubname}."\n";
```

#### getLocalInfo()

> Execute get_info callback with nimRequest and add all field to the robot.

```perl
$robot->getLocalInfo();
print $robot{hubname}."\n";
```

#### getHub() 

```perl
my ($RC,$Hub) = robot->getHub();
if($RC == NIME_OK) {
    # Exploit $hub as ref Hash.
}
```

#### getLocalHub()

```perl
robot->getLocalHub();
```

#### getPackages() : array 

```perl
my ($RC,Packages) = robot->getPackages();
if($RC == NIME_OK) {
   # ...
}
```

#### getLocalPackages() : array 

Same as getPackages() but with nimRequest 

#### getArrayProbes() : array 

```perl
my ($RC,@Probes) = robot->getArrayProbes();
if($RC == NIME_OK) {
   # ...
}
```

#### probeExist(probeName: string) : NIMRC

```perl 
my ($RC,$HashProbe) = robot->probeExist('Checkconfig');
if($RC == NIME_OK) {
    foreach my $key (keys %{ $HashProbe }) {
        $Console->print("$key => $HashProbe->{$key}");
    }
}
```

#### probeRestart(probeName: string) : NIMRC
#### probeDeactivate(probeName: string) : NIMRC
#### probeActivate(probeName: string) : NIMRC 

```perl
my $rc = robot->probeRestart('logmon');
if($RC == NIME_OK) {
    # ...
}
```