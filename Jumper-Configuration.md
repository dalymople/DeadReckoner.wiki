# How to setup the Jumpers

## Why have jumpers
The jumpers are on the board because the four signal lines are shared by the I2C, UART and SPI busses. The jumpers make sure that you can disconnect the busses on the header from the busses on the board. They

## Ok how do I set them up
By default the I2C signals are the only signals connected to the header. If you don't want these connected you will need to cut the traces with a sharp knife. To close an open jumper you will need to solder a bridge across the gap.<br>
**Legend.** closed [x], open [ ] or no effect `-`.

| **Jumper**  	| I2C 	| UART 	| SPI 	|
|-------------	|-----	|------	|-----	|
| JP1 (D_SEL) 	| [ ]  	| [ ]  	| [x] 	|
| JP2         	| -   	| -    	| -   	|
| JP3         	| [x] default 	| -    	| [ ]  	|
| JP4         	| [x] default 	| -    	| [ ]  	|
| JP5         	| -   	| [x]  	| [ ]  	|
| JP6         	| -   	| [x]  	| [ ]  	|
| JP7         	| -   	| -    	| -   	|
| JP8         	| -   	| -    	| -   	|
| JP9         	| -   	| -    	| -   	|
| JP10        	| [ ]  	| -    	| [x] 	|
| JP11        	| -   	| [ ]  	| [x] 	|
| JP12        	| -   	| [ ]  	| [x] 	|
| JP13        	| [ ]  	|      	| [x] 	|

