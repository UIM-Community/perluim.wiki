# Main 

# API

#### setLog(log)

#### setAuthentification(login: string,password: string)

#### HTTP(method: string,url: string) 

#### getLocalRobot() 

Get the robot where you script is launched.

```perl
my ($RC,$Robot) = main->getLocalRobot();
if($RC == NIME_OK) {
    $Console->print("$Robot->{name}");
}
```

#### getAllRobots() 

```perl
my @Robots = main->getAllRobots();
```

#### getLocalHub()

Get the hub where the script is executed.

```perl
my ($RC,$hub) = main->getLocalHub();
if($RC == NIME_OK) {
    $Console->print("$hub->{name}");
}
```

#### getArrayHubs()

```perl
my @Hubs = main->getArrayHubs();
foreach my $hub (@Hubs) {
    # ...
}
```

#### getHashHubs() 

```perl 
my %Hubs = main->getHashHubs();
foreach my $hub (values %Hubs) {
    print $hub->{name}."\n";
}
```

#### createDirectory(path: string) 

```perl
main->createDirectory('ouput/test');
```

#### getDate() 

Return a date like this `20161121_181718`

#### getHashRobots(hubname: string,hubserver: string)

#### getArrayRobots(hubname: string,hubserver: string)

#### getLocalArrayRobots(retry: number)

Get robotslist from the hub where the script is launched.

```perl
my @Robots = main->getLocalArrayRobots(3);
if(scalar @Robots > 0) {
    # ...
}
```

#### doSleep(nTime: number)

Sleep the script for 'nTime'.