# HUB.pm API

## API 

#### removeRobot(robotname: string) : NIMRC 

```perl
my $RC = hub->removeRobot('test_robot');
if($RC == NIME_OK) {
    # ...
}
```

#### getRobots(robotname?: string): (NIMRC,PDS)

```perl
my ($RC,$PDS) = hub->getRobots();
if($RC == NIME_OK) {
    # ...
}
```

#### getArrayRobots() : array 

```perl
my @Robots = hub->getArrayRobots();
if(scalar @Robots > 0) {
    # ...
}
```

#### getHashRobots() : (NIMRC,hash)

```perl
my ($RC,%Robots) = hub->getHashRobots();
if($RC == NIME_OK) {
    foreach my $robotName (keys %Robots) {
    }
}
```

#### getArchivesPackages(name: string,version: string): (NIMRC,array)

```perl 
my ($RC,@Packages) = hub->getArchivePackages();
if($RC == NIME_OK) {
    # ...
}
```

#### ade_addPackageSyncRule(pkg: package): NIMRC 

```perl
my $RC = hub->ade_addPackageSyncRule(pkg);
if($RC == NIME_OK) {
    # ...
}
```

#### deletePackage(name: string,version: string) : NIMRC

```perl
my $rc = hub->deletePackage('name','version');
if($RC == NIME_OK) {
    # ...
}
```

#### probeVerify(probeName: string): NIMRC

```perl
my $rc = hub->probeVerify('logmon');
if($RC == NIME_OK) {
    # ...
}
```