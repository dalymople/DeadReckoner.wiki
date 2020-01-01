# How to setup the Jumpers

## Why have jumpers
The jumpers are on the board because the four signal lines are shared by the I2C, UART and SPI busses. The jumpers make sure that you can select the appropriate bus.

## Ok how do I set them up
To open a closed jumper you will need to cut the trace with a sharp knife. To close an open jumper you will need to solder a bridge across the gap.<br>
**Legend.** closed [x], open [ ], or no effect `-`.

| **Jumper**  	| I2C 	| UART 	| SPI 	| Default 	| Purpose                       |
|-------------	|-----	|------	|-----	|-------------	|-------------------------------|
| JP1 	        | [ ]  	| [ ]  	| [x] 	| [ ] 	 	| Allows bus selection          |
| JP2         	| - 	| -    	| -   	| [x] 	 	| I2C pull up resistors to +3v3 |
<br>


