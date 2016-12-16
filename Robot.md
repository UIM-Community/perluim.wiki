# Robot API

## Variables 

## Constructor 

Robot object take a PDS argument. 

## API

### getInfo()

> Execute get_info callback and add all field to the robot.

```perl
$robot->getInfo();
print $robot{hubname}."\n";
```

---

### getLocalInfo()

> Execute get_info callback with nimRequest and add all field to the robot.

```perl
$robot->getLocalInfo();
print $robot{hubname}."\n";
```

---

### getHub() 

```perl
my ($RC,$Hub) = robot->getHub();
if($RC == NIME_OK) {
    # Exploit $hub as ref Hash.
}
```

---

### getLocalHub()

```perl
robot->getLocalHub();
```

---

### getPackages() : array 

Get installed packages on the robot.

```perl
my ($RC,Packages) = robot->getPackages();
if($RC == NIME_OK) {
   # ...
}
```

---

### getLocalPackages() : array 

Same as getPackages() but with nimRequest 

---

### getArrayProbes() : array 

Get installed probes on the robot.

```perl
my ($RC,@Probes) = robot->getArrayProbes();
if($RC == NIME_OK) {
   # ...
}
```

---

### probeConfig_set(probeName: string,section: string,key: string,value: string)

```perl
my $RC = robot->probeConfig_set('cdm','setup','loglevel','2');
if($RC == NIME_OK) {
   # ...
}
```

---

### probeConfig_get(probeName: string,var?: string)

> If you enter var argument, the method return only value. Else it return a hash value.

```perl
my ($RC,$loglevel) = robot->probeConfig_get('cdm','setup/loglevel');
if($RC == NIME_OK) {
   $Console->print("$loglevel");
}
```

**Exemple 2 with hash value** 

```perl
my ($RC,$Hash) = robot->probeConfig_get('cdm');
if($RC == NIME_OK) {
   foreach my $key (keys %{ $Hash }) {
       $Console->print("$key => $Hash->{$key}");
   }
}
```

---

### getRobotCFG(filepath: string) : NIMRC 

> The file is saved with format : robot_$self->{name}_.cfg

```perl 
my $RC = robot->getRobotCFG('output/$ExecutionDate');
if($RC == NIME_OK) {
    # Do actions here on robot.cfg 
}
```

---

### probeExist(probeName: string) : NIMRC

```perl 
my ($RC,$HashProbe) = robot->probeExist('Checkconfig');
if($RC == NIME_OK) {
    foreach my $key (keys %{ $HashProbe }) {
        $Console->print("$key => $HashProbe->{$key}");
    }
}
```

---

### probeRestart(probeName: string) : NIMRC
### probeDeactivate(probeName: string) : NIMRC
### probeActivate(probeName: string) : NIMRC 

```perl
my $rc = robot->probeRestart('logmon');
if($RC == NIME_OK) {
    # ...
}
```

--- 

### removeProbe(packageName: string,probeName: string) : NIMRC 

> Unstable method 

```perl
my $rc = robot->removeProbe('package','probe');
if($RC == NIME_OK) {
    # ...
}
```

--- 

### updateOrigin(value) : NIMRC
### updateDomain(value) : NIMRC
### updateUsertag2(value) : NIMRC
### updateSecondary(domain,hubname,hubrobot_name) : NIMRC

---

### setMaintenance(state: 'actif' | 'inactif',time?: number) 

```perl
my $rc = robot->setMaintenace('actif',31536000); # => 1 month 
if($rc == NIME_OK) {
    # ...
}
```

--- 

### moveRobot(domain,source_hubname,source_robot,primary_hub,primary_servername,secondary_hub,secondary_servername) : NIMRC

> Warning moveRobot is executed in two callbacks 