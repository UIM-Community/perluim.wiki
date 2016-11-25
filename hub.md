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

#### archive() : archive 

Return archive class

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

#### probeList(probeName: string) 

```perl
my ($RC,$ProbeList) = hub->probeList('cdm'); 
if($RC == NIME_OK) {
    $ProbeList->{cdm}
}
```

#### tunnelsList(): NIMRC,Tunnels

```perl
my ($RC,@Tunnels) = hub->tunnelsList();
if($RC == NIME_OK) {
    foreach(@Tunnels) {
        $Console->print($_->{id});
    }
}
```

#### queueState(queueName,state): NIMRC

Active or deactive a queue (with 1 or 0 as state argument).

```perl
my $RC = hub->queueState('HUB_QUEUE_1',1); 
if($RC == NIME_OK) {
    # ...
}
```

#### queueDelete(queueName): NIMRC

```perl
my $RC = hub->queueDelete('HUB_QUEUE_1'); 
if($RC == NIME_OK) {
    $Console->print("Queue deleted successfully");
}
```

#### queueList(): NIMRC,queues

```perl
my ($RC,@Queues) = hub->queueList();
if($RC == NIME_OK) {
    foreach(@Queues) {
        $Console->print($_->{subject});
    }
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