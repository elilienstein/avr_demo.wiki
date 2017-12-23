This is an interesting programming and electronics project demonstrating multiplexing and persistence of vision - and is especially recommended if you want to get some soldering practice. The project uses the C programming language and no Arduino libraries or IDE are required.  I ran into a few obstacles compiling the source code and flashing the chip, as detailed below.

Compiler error message #1: “return type of ‘main’ is not ‘int’”

The method signature was uint8_t main(void)

uint8_t is a typedef of unsigned char, an unsigned integer with 8 bits minimum. I don’t understand either why size was an important assumption in the code or why it didn’t compile as written, but I changed the return value to int (which is 32 bits on the machine I used) and the problem went away:

 int main(void)
 

Compiler error message #2: “__builtin_avr_delay_cycles expects a compile time integer constant”

I looked that up in avr_libc documentation for<util/delay.h> and found this:

“The implementation of _delay_ms() based on __builtin_avr_delay_cycles() is not backward compatible with older implementations. In order to get functionality backward compatible with previous versions, the macro "__DELAY_BACKWARD_COMPATIBLE__" must be defined before including this header file.”

So, just write the macro into your code as

#define DELAY__BACKWARD_COMPATIBLE__
(A note on the _delay_ms() function : main.c uses the draw() function to display a pattern on the matrix. As indicated in the method signature, a bitmap is passed as the first argument and the delay as the second argument to vary the display is passed to _delay_ms() .)

void draw(uint8_t buffer[4][4], uint8_t delay)
*************************

One problem uploading the hex file:

“avrdude: stk500_recv(): programmer is not responding

avrdude: stk500_getsync() attempt 1 of 10: not in sync: resp=0x00

… “

Instead of  ‘make program’ which pulls information from the Makefile, I created the equivalent(?) command line:   avrdude -F -V -c arduino -p ATMEGA328P -P /dev/ttyACM0 -b 115200 -U flash:w:main.hex