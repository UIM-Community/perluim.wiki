# Alarmsmanager

This class has been created to manage alarms from configuration file.

> Dev stage :  Add a way to put variable into message!

```perl
my $CFG = Nimbus::CFG->new("myprobe.cfg");

my $alarm_manager
$alarm_manager = new perluim::alarmsmanager(\$CFG->{messages});
$alarm_manager->call('lost_contact');
my ($RC,$alarmid) = $alarm_manager->call('critical_alarm');
if($RC) {
    $Console->print($alarmid);
}

# Save the alarm directly into a variable !
my $alarm_lostcontact = $alarm_manager->get('lost_contact'); 
$alarm_lostcontact->call();
```

## API 

#### call(alarmName: string,message?: string) : BOOLEAN

#### get(alarmName: string)