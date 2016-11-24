# HUB.pm API

## API 

#### getInfo() : NIMRC,HASH

Execute the callback "get_info" from controller probe.

```perl
my ($RC,$HashInfo) = hub->getInfo();
if($RC == NIME_OK) {
    $Console->print($HashInfo->{processor_type});
}
```

#### getEnv(variable?: string) : NIMRC,HASH

Execute the callback "get_environment" from controller probe.

```perl
my ($RC,$HashEnv) = hub->getEnv('PERL5LIB');
if($RC == NIME_OK) {
    $Console->print('Perl5Lib is installed on this hub!');
}
```

#### removeRobot(robotname: string) : NIMRC 

Unsubsribe robot from a hub. 

```perl
my $RC = hub->removeRobot('test_robot');
if($RC == NIME_OK) {
    # ...
}
```

#### getRobots(robotname?: string): (NIMRC,PDS)

Get all robots or only one by putting the name at first argument. (As HASH)

```perl
my ($RC,$PDS) = hub->getRobots();
if($RC == NIME_OK) {
    # ...
}
```

#### getArrayRobots() : array 

Get all robots in a array.

```perl
my ($RC,@Robots) = hub->getArrayRobots();
if($RC == NIME_OK) {
    # ...
}
```

#### getHashRobots() : (NIMRC,hash)

Get all robots in a hash (Key equal robotName, value equal robot class).

```perl
my ($RC,%Robots) = hub->getHashRobots();
if($RC == NIME_OK) {
    foreach my $robotName (keys %Robots) {
    }
}
```

#### getArchivesPackages(name: string,version: string): (NIMRC,array)

Get all archive packages from a hub.

```perl 
my ($RC,@Packages) = hub->getArchivePackages();
if($RC == NIME_OK) {
    # ...
}
```

#### ade_addPackageSyncRule(pkg: package): NIMRC 

Add synchronisation rule to the ADE.

```perl
my $RC = hub->ade_addPackageSyncRule(pkg);
if($RC == NIME_OK) {
    # ...
}
```

#### deletePackage(name: string,version: string) : NIMRC

Delete a package from archive.

```perl
my $rc = hub->deletePackage('name','version');
if($RC == NIME_OK) {
    # ...
}
```

#### probeList(probeName: string) 

```perl
my ($RC,$ProbeList) = hub->probeList('cdm'); 
if($RC == NIME_OK) {
    $ProbeList->{cdm}
}
```

#### probeVerify(probeName: string): NIMRC

Probe_verify callback from controller.

```perl
my $rc = hub->probeVerify('logmon');
if($RC == NIME_OK) {
    # ...
}
```