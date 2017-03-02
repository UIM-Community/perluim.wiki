# Robot API

## Variables 

| Name | Type |
| --- | --- | 
| name | string |
| origin | string |
| addr | string |
| port |  number |
| version | string |
| ip | string |
| status | number |
| os_major | string |
| os_minor | string |
| os_user1 | string |
| os_user2 | string |
| os_description | string |
| ssl_mode | string |
| device_id | string |
| metric_id | string |

--- 

> Extended by **getInfo callback**.

| Name | Type |
| --- | --- |
| hubname | string |
| hubip | string |
| domain | string |
| robotip | string |
| hubrobotname | string |
| uptime | number |
| started | string date |
| os_version | string |
| workdir | string |
| log_level | number |
| source | string |

---

> Extended by **getHub callback** 

| Name | Type |
| --- | --- |
| phub_domain | string |
| phub_name | string |
| phub_robotname | string |
| phub_ip | string |
| phub_dns_name | string |
| phub_port | string |
| shub_domain | string |
| shub_name | string |
| shub_robotname | string |
| shub_ip | string |
| shub_dns_name | string |
| shub_port | string |

## Constructor 

The robot Object take a pds as argument. You can create this PDS by yourself or take one from a nimsoft Request.

```perl
my $PDS = pdsCreate();
my ($RC,$NMS_RES) = nimNamedRequest("/DOMAIN/HUBNAME/ROBOTNAME/hub","getrobots",$PDS);
pdsDelete($PDS);

my @RobotsList = ();
if($RC == NIME_OK) {
    my $ROBOTS_PDS = Nimbus::PDS->new($NMS_RES);
    for( my $count = 0; my $ROBOTNFO = $ROBOTS_PDS->getTable("robotlist",PDS_PDS,$count); $count++) {
        my $ROBOT = new perluim::robot($ROBOTNFO);
        push(@RobotsList,$ROBOT);
    }
}
```

## API

### (local_)getInfo()
> Return NIMRC

Execute `get_info` callback from controller and add all fields directly to the robot.

```perl
my $RC = $robot->getInfo();
if($RC == NIME_OK) {
    $Console->print($robot->{hubname});
}
```

---

### (local_)getHub() 
> Return NIMRC

```perl
my $RC = $robot->getHub();
if($RC == NIME_OK) {
    $Console->print($robot->{phub_name});
}
```

---

### (local_)getHub_asHash() 
> Return NIMRC,Hash

```perl
my ($RC,$Hash) = $robot->getHub_asHash();
if($RC == NIME_OK) {
    # Exploit $hub as ref Hash.
}
```

---

### (local_)packagesArray()
> Return NIMRC,Array of package

Get installed packages on the robot.

```perl
my ($RC,Packages) = $robot->packagesArray();
if($RC == NIME_OK) {
   # ...
}
```

---

### (local_)probesArray()
> Return NIMRC,Array of probes

Get installed probes on the robot.

```perl
my ($RC,@Probes) = $robot->getArrayProbes();
if($RC == NIME_OK) {
   # ...
}
```

---

### (local_)probeConfig_set(probeName: string,section: string,key: string,value: string)
> Return NIMRC

```perl
my $RC = $robot->probeConfig_set('cdm','setup','loglevel','2');
if($RC == NIME_OK) {
   # ...
}
```

---

### (local_)probeConfig_get(probeName: string,var?: string)
> Return NIMRC,Hash or value config

> If you enter var argument, the method return only value. Else it return a hash value.

```perl
my ($RC,$loglevel) = $robot->probeConfig_get('cdm','setup/loglevel');
if($RC == NIME_OK) {
   $Console->print("$loglevel");
}
```

**Exemple 2 with hash value** 

```perl
my ($RC,$Hash) = $robot->probeConfig_get('cdm');
if($RC == NIME_OK) {
   foreach my $key (keys %{ $Hash }) {
       $Console->print("$key => $Hash->{$key}");
   }
}
```

---

### (local_)getRobotCFG(filepath: string)
> Return NIMRC

> The file is saved with format : robot_$self->{name}_.cfg

```perl 
my $RC = $robot->getRobotCFG('output/$ExecutionDate');
if($RC == NIME_OK) {
    # Do actions here on robot.cfg 
}
```

---

### scanRobotCFG(filepath: string,key: string,value: string)
> Return Boolean

Test robot configuration and return 1 or 0 if we find the expected key/value. (Beta feature).

---

### (local_)probeExist(probeName: string)
> Return NIMRC,Hash of probe

```perl 
my ($RC,$HashProbe) = $robot->probeExist('Checkconfig');
if($RC == NIME_OK) {
    foreach my $key (keys %{ $HashProbe }) {
        $Console->print("$key => $HashProbe->{$key}");
    }
}
```

---

### (local_)probeRestart(probeName: string)
### (local_)probeDeactivate(probeName: string)
### (local_)probeActivate(probeName: string) 
> Return NIMRC

```perl
my $RC = $robot->probeRestart('logmon');
if($RC == NIME_OK) {
    # ...
}
```

--- 

### (local_)removeProbe(packageName: string,probeName: string)
> Return NIMRC

**Unstable method**. Stable implementation for R4.0

```perl
my $rc = robot->removeProbe('package','probe');
if($RC == NIME_OK) {
    # ...
}
```

--- 

### updateOrigin(value)
### updateDomain(value)
### updateUsertag2(value)
### updateSecondary(domain,hubname,hubrobot_name)
> Return NIMRC

No local implementation. **Roadmap R4.0**

---

### setMaintenance(state: 'actif' | 'inactif',time?: number) 
> Return NIMRC

```perl
my $RC = robot->setMaintenace('actif',31536000); # => 1 month 
if($RC == NIME_OK) {
    # ...
}
```

--- 

### moveRobot(domain,source_hubname,source_robot,primary_hub,primary_servername,secondary_hub,secondary_servername) : NIMRC

> Warning moveRobot is executed by two callbacks 

--- 

### (local_)cacheClean()
> Return NIMRC

Clean the robot cache. Useful if you want to push information like `origin` or `os_user2` to the hub.