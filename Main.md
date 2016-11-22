# Main 

# API

#### setLog(log)

Apply perluim::log Object to the main class.

```perl
main->setLog($Console)
```

#### setAuthentification(login: string,password: string)

Set authentification for HTTP method (UMP).

#### HTTP(method: string,url: string) 

> Dont forget to do main->setAuthentification('login','password');

**Exemple from my script alarms_management :** 
```perl
my $HTTP_Res = main->HTTP("GET","$UMP_Pool->{active}/rest/alarms");
if($HTTP_Res->{"_rc"} == 200) {
    my $HASH_UMP_Alarms = JSON->new->utf8(1)->decode( $HTTP_Res->decoded_content );
    my @ARR_Alarms = ();
    foreach my $alarm ( @{ $HASH_UMP_Alarms->{"alarm"} } ) {
        push(@ARR_Alarms,new perluim::alarms($alarm));
    }
}
```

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
my ($RC,@Hubs) = main->getArrayHubs();
foreach my $hub (@Hubs) {
    # ...
}
```

#### getHashHubs() 

```perl 
my ($RC,%Hubs) = main->getHashHubs();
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

#### getHashRobots(hubname: string,hubserver: string) : (NIMRC,HASH)

Get robots hash from a specific hub.

```perl
my ($RC,%Robots) = main->getHashRobots('SuperHub','sy5dvv0854');
if($RC == NIME_OK) {
    foreach my $Robot (values %Robots) {

    }
}
```

#### getArrayRobots(hubname: string,hubserver: string) : (NIMRC,ARRAY)

Get robots array from a specific hub.

```perl
my ($RC,@Robots) = main->getHashRobots('SuperHub','sy5dvv0854');
if($RC == NIME_OK) {
    foreach my $Robot (@Robots) {

    }
}
```

#### getLocalArrayRobots(retry: number)

Get robotslist from the hub where the script is launched.

```perl
my ($RC,@Robots) = main->getLocalArrayRobots(3);
if($RC == NIME_OK) {
    foreach my $Robot (@Robots) {

    }
}
```

#### probeList(probeName: string) 

```perl
my ($RC,$ProbeList) = main->probeList('cdm'); 
if($RC == NIME_OK) {
    $ProbeList->{cdm}
}
```

#### doSleep(nTime: number)

Sleep the script for 'nTime'.

```perl
main->doSleep(10); # Equal to 10 secondes
```