# Perluim 5 preview 

## New request class

This new request object will bring a better Object oriented method for your OO code. Pre-declare your request and use it any time you want by changing the data (or not ?). 

```perl
my $nc = uimRequest({
    probe => "hub",
    callback => "getrobots"
}); 
$nc->({ 
   data => { name => "serverName" }
}); 
if($nc->{"rc"} == NIME_OK) {
    
}
```

This request is a lot more explicit and bring a better management for API or framework (Like this one). It allow to manage nimRequest and nimNamedRequest very easily into the whole framework.

```perl
my $PDS = pdsCreate();
pdsPUT_PCH("key","value");
$nc->trace($Logger);
if( $nc->($PDS) == NIME_OK ) {

}
pdsDelete($PDS); 
```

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

