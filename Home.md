Welcome to the MillisTimer for Arduino wiki!

Install library in Arduino IDE and use it to call a function every x ms in non blocking way. The library uses millis counter to do so.

Include the library to your project:
`#include <MillisTimer.h>`

In your main sketch create MillisTimer object and provide the delay in ms.

`MillisTimer tim1(1000);`
