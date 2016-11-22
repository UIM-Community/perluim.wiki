# Probe

Exemple : 

```perl
my ($RC,$Hub) = $SDK->getLocalHub();
if($RC == NIME_OK) {
    my @Probes;
    ($RC,@Probes) = $Hub->probeList();
    if($RC == NIME_OK) {
        foreach(@Probes) {
            $Console->print("Probe name => $_->{name}");
            my $rc_log = $_->getLog("output/$Execution_Date");
            if($rc_log != NIME_OK) {
                $Console->print("Failed to get log! $_->{group}",1);
            }

            my $rc_cfg = $_->getCfg("output/$Execution_Date");
            if($rc_cfg != NIME_OK) {
                $Console->print("Failed to get cfg!",1);
            }
        }
    }
}
```

# API 

#### getCfg(filepath: string)

#### getLog(filepath: string)

#### setKey(section: string,key: string,value: string) 

It's probe_config_set callback from controller probe.

```perl 
my $RC = probe->setKey('setup','loglevel','3);
if($RC == NIME_OK) {
   # ... Action ok
}
```

#### getKey(var?: string) 

It's probe_config_get callback from controller probe.

```perl
my ($RC,$loglevel) = probe->getKey('setup/loglevel'); 
if($RC == NIME_OK) {
   $Console->print($loglevel);
}
```