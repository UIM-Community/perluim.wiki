# Utils 

Set of usefull methods.

## Methods 

#### getDate() 

Return date (now). 

---

#### getTerminalInput() 

Ask for terminal input (and return the string value).

```perl
my $input = perluim::utils::getTerminalInput(); 
if($input eq "yes") {
    # ...
}
```

---

#### minIndex() 

Return the lower index of ref Array. 

```perl
my @Arr = (1,5,8,3,10);
my $lowerIndex = perluim::utils::minIndex(\@Arr); 
print "$lowerIndex\n"; # Return 1
``` 

---