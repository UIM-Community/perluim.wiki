# Nimdate 

Exemple from alarms_management probe : 

```perl
my $nimDate = new perluim::nimdate($_->{timeLast});
$Console->print("Difference from now => ".abs($nimDate->{diff})." seconds");
``` 

## API 

#### parse() : void 

> This method is called into the constructor.