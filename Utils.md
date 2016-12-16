# Utils 

Set of usefull methods.

## Methods 

### doSleep(count: number) 

Sleep the script for `count` second.

---

### createDirectory(path: string) 

Create directory. Can create multiple depth directory like `t1/t2/t3` => It will create t1 , t2 and t3 directory.

--- 

### randomString(length: number) 

Return a random string of length `x` with A-Z and 0-9 caracters.

---

### getDate() 

Return date (now). 

---

### getTerminalInput() 

Ask for terminal input (and return the string value).

```perl
my $input = perluim::utils::getTerminalInput(); 
if($input eq "yes") {
    # ...
}
```

---

### minIndex() 

Return the lower index of ref Array. 

```perl
my @Arr = (1,5,8,3,10);
my $lowerIndex = perluim::utils::minIndex(\@Arr); 
print "$lowerIndex\n"; # Return 1
``` 

---