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

> Not implemented 

#### getLocalHub()

```perl
robot->getLocalHub();
```

#### getPackages() : array 

```perl
my @Packages = robot->getPackages();
if(scalar @Packages > 0) {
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

#### probeRestart(probeName: string) : NIMRC
#### probeDeactivate(probeName: string) : NIMRC
#### probeActivate(probeName: string) : NIMRC 

```perl
my $rc = robot->probeRestart('logmon');
if($RC == NIME_OK) {
    # ...
}
```