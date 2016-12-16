# UMP

```perl
my $CFG = Nimbus::CFG->new("test_probe.cfg");
my @ARR_UMP         = split(",",$CFG->{"ump"}->{"servers"});
my $UMP_Pool        = new perluim::ump(@ARR_UMP);

$UMP_Pool->checkPool("rest_user","rest_password");
if(not $UMP_Pool->isConnected()) {
    $Console->print("Unable to connect on one of the configuration ump in the pool!",1);
    $Console->close();
    exit(1);
}
else {
    $Console->print("Selected Active UMP is => $UMP_Pool->{active}",3);
}
```

## API

### isConnected() 
> Return boolean

Return 1 or 0 (1 to say the connected is sucessfull).

--- 

### checkPool(login: string,password: string) 

Connect to one UMP.