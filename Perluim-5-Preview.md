# Perluim 5 preview 

## New request class

```perl
my $nc = uimRequest({
    probe => "hub",
    callback => "getrobots",
    data => { name => "serverName" }
}); 
$nc->execute(); 
if($nc->{"rc"} == NIME_OK) {
    
}
```

This new method bring new way to setup explicit call with the probe name or the port ( if you put the port that mean we have to call a nimRequest in background). Data can contain a hash table or a PDS object.

I'm working on a fallback for timeout properties. 

It provide a better way to implement local or global request into the core API too. 

## Probe class 

PerlUIM 5 will bring a new OO structure with a map for all probes.

```perl
use perluim::probes::controller;
use perluim::robot; 

my $controller = $robot->getProbe('controller'); 
$controller->get_info(); 

# etc... 
```

All probes class are extended from a abstracted class perluim::probe. 

## Server class 

This is one of the main goal of this version. Bring a new interface for daemon probe.

```perl
use perluim::daemon; 

my $server = new perluim::daemon(); 

my $cb_getinfo = sub {
     my ($name,$fork,$force) = @_; 
}

my $sd_getinfo = $server->register_callback("get_info",$cb_getinfo,{
    name => "STR",
    nbFork => "INT",
    force => "BOOL"
});
$server->scheduleCallback($sd_getinfo,{ Hour => 3 , Min => 30 }); 
```

This is a example ! 