A known issue when people try to get their first program to run on Badgerboard is they get a error that looks like:
    
    Documents\Arduino\libraries\badgerboard-master\src\badger.h:9:20: error: 
    'Serial1' was not declared in this scope

This error most likely is caused by choosing wrong board
Double check if you have chosen "LilyPad Arduino USB" as your board
**Tools -> Board -> LilyPad Arduino USB**

