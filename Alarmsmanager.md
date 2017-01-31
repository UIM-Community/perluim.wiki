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

### call(alarmName: string,hashVariables?: hash)
> Return boolean,AlarmID

##### Configuration file (PDS) : 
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

##### Script (main)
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

### get(alarmName: string)
> Return AlarmsTask

```perl
my $alarm_manager = new perluim::alarmsmanager($CFG,"messages");
my $callback_fail = $alarm_manager->get('callback_fail');
$callback_fail->call({ 
    callback => "test", 
    probe => 'cdm', 
    hubname=> 'GLNMS-PHUB'
});
```

# AlarmsTask

AlarmsTask is a sub class for AlarmsManager.

## Variables 

| Name | Type |
| --- | --- |
| name | string |
| message | string |
| severity | number |
| token | string |
| subsystem | string | 

##### How to use variables

```perl
$Console->print($alarmsTask->{variableName});
```

## API

### call(hashRef: hash)
> Return boolean,AlarmID

```perl
my $callback_fail = $alarm_manager->get('callback_fail');

$Console->print("Severity of callback_fail equal => $callback_fail->{severity}");
$callback_fail->call({ 
    callback => "test", 
    probe => 'cdm', 
    hubname=> 'GLNMS-PHUB'
});
```

### (unstable) customCall(alarmHashRef: hash,type: string) 
> Return NimRC,AlarmID 

Custom call use spooler post_raw callback from the robot in argument. All defaults tags like `met_id`, `origin`, are enriched automatically.

```perl
my $spooler_fail = $alarm_manager->get('spooler_fail');
my %AlarmObject = (
    hubname => "$hub->{name}",
    robot => $robot,
    domain => "$Domain",
    probe => "selfmonitoring"
);
my ($rc_alarm,$alarmid) = $spooler_fail->customCall(\%AlarmObject);

if($rc_alarm == NIME_OK) {
    $Console->print("Alarm generated : $alarmid - [$spooler_fail->{severity}] - $spooler_fail->{subsystem}");
}
else {
    $Console->print("Failed to create alarm!",1);
}
```