## What is an RTOS?
An RTOS(Real Time Operating System) is an operating system designed to work with real time incoming data. It uses some ideas that full OS's use such as scheduling and threading, while having the timing guarantees that running bare-metal code (for example Arduino) provides. Its used in scenarios where you want higher level functioning that a traditional operating system would provide, without the overheads and protections that a traditional OS needs to have.

## Why do we want an RTOS?
In our case we have an action that we need to complete every 2ms(sampling the ADC channels), while we also have an action that we would like to run in the meantime but isn't time sensitive(transmitting the data serially). At the current moment we can't control the priority that these tasks happen at since they both just happen whenever they want. If we use a more powerful system such as this with more complex software we can switch quicker between processes and have a queuing system for transmitting packets whenever possible without affecting the sampling rate.

## What do we need for our RTOS?
How these things work is that we get any Microcontroller that can run code on it, then for that board we will find a specific RTOS implementation that is designed to run on that board. Its the same as writing any code onto an Arduino except the code is more complex.
### Hardware
We are looking at [this](https://www.digikey.com/en/product-highlight/s/stmicroelectronics/stm32-f7) controller at the moment because I want to learn about ARM processors, and it seems capable of doing everything we want.

### Software
We are going to use a RTOS called [FreeRTOS](https://en.wikipedia.org/wiki/FreeRTOS) because it is licensed for free, has support for a variety of devices, has simple code with libraries for things like i2c, and it was recommended to me.