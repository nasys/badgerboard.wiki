#### Issue 1 ('Serial1' was not declared in this scope)
A known issue when people try to get their first program to run on Badgerboard is they get a error that looks like:
    
    Documents\Arduino\libraries\badgerboard-master\src\badger.h:9:20: error: 
    'Serial1' was not declared in this scope

This error most likely is caused by choosing wrong board
Double check if you have chosen "LilyPad Arduino USB" as your board
**Tools -> Board -> LilyPad Arduino USB**
<a href="https://s30.postimg.org/69atdco75/Screen_Shot_2016_12_13_at_16_11_48.png" target="_blank">Pic 1</a>


#### Issue 2

Another common mistake is that people paste the original **devEUI**, **appEUI** and **appKey** to their code.
Like this:

## WRONG !!!!!

	const uint8_t devEUI[8] = {
	1111222233334444
	};

	const uint8_t appKey[16] = {
	11111111111122222222222233333333
	};

	const uint8_t appEUI[8] = {
	1122334455667788
	};

In Arduino code your **devEUI**, **appEUI** and **appKey** are represented by char array and should look similar to this example

## RIGHT 👍 

	const uint8_t devEUI[8] = {
	0x11, 0x11, 0x22, 0x22,
	0x33, 0x33, 0x44, 0x44
	};

	const uint8_t appKey[16] = {
	0x11, 0x11, 0x11, 0x11,
	0x11, 0x11, 0x22, 0x22,
	0x22, 0x22, 0x22, 0x22,
	0x33, 0x33, 0x33, 0x33
	};

	const uint8_t appEUI[8] = {
	0x11, 0x22, 0x33, 0x44,
	0x55, 0x66, 0x77, 0x88
	};
