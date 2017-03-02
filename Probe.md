# Probe

## Introduction exemple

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

## Variables 

| Name | Type |
| --- | --- |
| name | string |
| addr | string |
| robotname | string |
| description | string |
| group | string |
| active | number |
| type | string |
| command | string |
| config | string |
| logfile | string |
| workdir | string |
| arguments | string |
| pid | number |
| times_started | any | 
| last_started | string date | 
| pkg_name | string |
| pkg_version | string |
| pkg_build | string | 
| process_state | number |
| port | number |
| times_activated | string date | 
| timespec | string |
| last_action | string |
| is_marketplace | number | 

## Constructor 

The probe constructor take three arguments : 

- First if the probe name.
- Second is a PDS object with all probes. 
- Third is the robot addr. 

> Roadmap : Rework of probe class planned for R4.0
## API 

### getCfg(filepath: string,customName: string)

Get probe configuration file and save it to `filepath` location. Complete the argument `customName` if you want to rename the file as you want.

---

### getLog(filepath: string)

Get probe log file and save it to `filepath` location.

---

### (local_)setKey(section: string,key: string,value: string) 
> Return NIMRC

It's the `probe_config_set` callback from controller probe.

```perl 
my $RC = probe->setKey('setup','loglevel','3);
if($RC == NIME_OK) {
   # ... Action ok
}
```

---

### (local_)getKey(var?: string) 
> Return NIMRC,Hash or unique value

It's the `probe_config_get` callback from controller probe.

```perl
my ($RC,$loglevel) = probe->getKey('setup/loglevel'); 
if($RC == NIME_OK) {
   $Console->print($loglevel);
}
```