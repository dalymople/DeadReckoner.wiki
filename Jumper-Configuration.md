# How to setup the Jumpers

## Why have jumpers
The jumpers are on the board because the four signal lines are shared by the I2C, UART and SPI busses. The jumpers make sure that you can disconnect the busses on the header from the busses on the board.

## Ok how do I set them up
By default the only jumpers that are closed are JP2, JP3 and JP4. These connect the I2C bus to the header along with the pull ups for the I2C bus. If you don't want these connected you will need to cut the traces with a sharp knife. To close an open jumper you will need to solder a bridge across the gap.<br>
**Legend.** closed [x], open [ ], or no effect `-`.

| **Jumper**  	| I2C 	| UART 	| SPI 	| Default 	|
|-------------	|-----	|------	|-----	|-------------	|
| JP1 (D_SEL) 	| [ ]  	| [ ]  	| [x] 	| [ ] 	 	|
| JP2         	| - 	| -    	| -   	| [x] 	 	|
| JP3         	| [x] 	| -    	| [ ]  	| [x] 	 	|
| JP4         	| [x] 	| -    	| [ ]  	| [x] 	 	|
| JP5         	| -   	| - 	| - 	| [ ] 	 	|
| JP6         	| -   	| -  	| -  	| [ ] 	 	|
| JP7         	| -   	| -    	| -   	| [ ] 	 	|
| JP8         	| -   	| [ ]  	| [x]  	| [ ] 	 	|
| JP9         	| -   	| [ ]  	| [x]  	| [ ] 	 	|
| JP10        	| [ ]  	| -    	| [x] 	| [ ] 	 	|
| JP11        	| -   	| [x]  	| [ ] 	| [ ] 	 	|
| JP12        	| -   	| [x]  	| [ ] 	| [ ] 	 	|
| JP13        	| [ ]  	| -    	| [x] 	| [ ] 	 	|
<br>
The special jumpers are as follows;<br>
JP2 - Connects the I2C bus pull up resistors to +3v3.<br>
JP5 - Connects the header to the external interrupt pin.<br>
JP6 - Connects the header to the Pulse Per Second (PPS) pin.<br>
JP7 - Connects the header to the reset pin.<br>
