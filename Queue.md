# Queue

Read-only class for queue. Get queue with
```perl
my ($RC,@QueueArray) = $hub->queueList(); 
if($RC == NIMEOK) {
    foreach my $Queue (@QueueArray) {
        $Logger->log($Queue->{addr});
    }
}
```

## Variables 

| Name | Type |
| --- | --- |
| section | string |
| active | number |
| type | string |
| subject | string |
| addr | string |
| bulk_size | number |