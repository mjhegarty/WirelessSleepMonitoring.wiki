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

## FreeRTOS Notes
FreeRTOS is kinda complicated so I'm going to start with high level notes for now then update to explain the base concepts better when I have more free time.
For now I am just going to explain which memory allocation policy we use and declaring our tasks

### Memory Allocation
RTOSs need to allocate memory from the heap like all processes, but unlike normal processes FreeRTOS doesn't just call malloc to get memory and free to get rid of memory.
There are special functions that the compiler uses called `pvPortMalloc` and `vPortFree`, which can be implemented in 5 different ways. I'm not going to go deep into explaining each of them, only the basic idea and how it is relevant to us

| # | Basic idea | Relevance to our project |
| - | - | - |
|1 | Basic model where memory is allocated at start and lasts for the whole lifetime of program with no free implemented.| This is deterministic which is good for us, if we used it we would need to statically allocate space at the start for a max queue size |
|2| Not recommended since 4 is better| N/A|
|3| Uses standard `malloc` and `free` functions temporarily suspends the scheduler to maintain thread safety | This would be a convenience factor more than anything, no real benefits for us imo|
|4| Allocates memory from heap at start of program then hands it out using first fit. Supports coalescencing. Non deterministic, but faster than most standard `malloc` and `free`| Seems useful for us since we will have a very simple case of dynamic memory usage where no fragmentation will occur|
|5| Like 4 but supports multiple memory spaces| We only need 1 memory space so not necessary. 