# Alarmsmanager

This class has been created to manage alarms from configuration file. You have just to call the alarm by the name and put all variables you need.

```perl
my $CFG = Nimbus::CFG->new("myprobe.cfg");

my $alarm_manager = new perluim::alarmsmanager($CFG,"messages");
$alarm_manager->call('lost_contact',{ var1 => 'xd' });
my ($RC,$alarmid) = $alarm_manager->call('critical_alarm');
if($RC == NIME_OK) {
    $Console->print($alarmid);
}

# Save the alarm directly into a variable !
my $alarm_lostcontact = $alarm_manager->get('lost_contact'); 
$alarm_lostcontact->call();
```

## API 

#### call(alarmName: string,hashVariables?: hash) : BOOLEAN,AlarmID

PDS : 
```xml
<messages>
    <callback_fail>
        message = Callback $callback failed for $probe on hub $hubname
        i18n_token = test
        severity = 2
        subsystem = test
    </callback_fail>
</messages>
```

Script (main)
```perl
my $alarm_manager = new perluim::alarmsmanager($CFG,"messages");
$alarm_manager->call('callback_fail',{ 
    callback => "test", 
    probe => 'cdm', 
    hubname=> 'GLNMS-PHUB'
});
```

Return (alarm)
> Callback test failed for cdm on hub GLNMS-PHUB

---

#### get(alarmName: string) : BOOLEAN,AlarmID

```perl
my $alarm_manager = new perluim::alarmsmanager($CFG,"messages");
my $callback_fail = $alarm_manager->get('callback_fail');
$callback_fail->call({ 
    callback => "test", 
    probe => 'cdm', 
    hubname=> 'GLNMS-PHUB'
});
```