# Main 

The main API is the basis of perluim framework. He let you make direct call to your hub (or to a remote hub if you know the nim addr). Right now the main API only return hubs and robots sub-class.

## Variables 

| Name | Type | 
| --- | --- |
| domain | string | 

##### How to use variables

```perl
$Console->print($UIM->{variableName});
```

## Constructor 

Main object only take the UIM Domain to be instancied.

```perl
my $UIM = new perluim::main('My-Domain'); 
$UIM->method(arguments); # Call method like this!
```

## API

> This API does'nt not contain **any nimRequest** (only nimNamedRequest). 

---

### getLocalRobot()
> Return NIMRC,Robot

Get the robot where you script is launched.

```perl
my ($RC,$Robot) = $UIM->getLocalRobot();
if($RC == NIME_OK) {
    $Console->print("$Robot->{name}");
}
```

---

### getAllRobots() 
> Return NIMRC,Hash of robot Object

Get all robots from your domain in a hash table with key equal to the robot name and value to the robot Object.

```perl
my ($RC,%Robots) = $UIM->getAllRobots();
if($RC == NIME_OK) {
    foreach my $robotName (keys %Robots) {
        $Console->print("Processing robot => $robotName"); 
        # Make other call here like : $Robots{$robotName}->probesArray();
    }
}
```

This function call internal methods `getArrayHubs()` and `getArrayRobots()`.

---

### getLocalHub()
> Return NIMRC,Hub Object

Get the hub where the script is executed.

```perl
my ($RC,$hub) = $UIM->getLocalHub();
if($RC == NIME_OK) {
    $Console->print("$hub->{name}");
}
```

---

### getArrayHubs(hubAddr?: string)
> Return NIMRC,Array of hub object

Get an array of all hubs. You can specify a default hubAddr to call (default is set to 'hub').

```perl
my ($RC,@Hubs) = $UIM->getArrayHubs();
foreach my $hub (@Hubs) {
    my ($RC_Robot,@Robots) = $hub->getArrayRobots(); 
    # ...
}
```

---

### getHashHubs(hubAddr?: string) 
> Return NIMRC,Hash of hub object

The key of returned hash is the name of the hub.

```perl 
my ($RC,%Hubs) = main->getHashHubs();
foreach my $hub (values %Hubs) {
    $Console->print($hub->{name});
}
```

--- 

### getHashRobots(hubname: string,hubserver: string)
> Return NIMRC,Hash of robot

Get robots hash from a specific hub.

```perl
my ($RC,%Robots) = main->getHashRobots('SuperHub','sy5dvv0854');
if($RC == NIME_OK) {
    foreach my $Robot (values %Robots) {

    }
}
```

--- 

### getArrayRobots(hubname: string,hubserver: string)
> Return NIMRC,Array of robot

Get robots array from a specific hub.

```perl
my ($RC,@Robots) = main->getHashRobots('SuperHub','sy5dvv0854');
if($RC == NIME_OK) {
    foreach my $Robot (@Robots) {

    }
}
```
