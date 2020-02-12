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
There are special functions that the compiler uses called `pvPortMalloc` and `vPortFree`, which can be implemented in 5 different ways. I'm not going to go deep into explaining each of them, only the basic idea and how it is relevant to us. Right now I think 4 will be our best bet for what we are trying to do since we will need to use some dynamic memory allocation for our queue of packets to transmit.

| # | Basic idea | Relevance to our project |
| - | - | - |
|1 | Basic model where memory is allocated at start and lasts for the whole lifetime of program with no free implemented.| This is deterministic which is good for us, if we used it we would need to statically allocate space at the start for a max queue size |
|2| Not recommended since 4 is better| N/A|
|3| Uses standard `malloc` and `free` functions temporarily suspends the scheduler to maintain thread safety | This would be a convenience factor more than anything, no real benefits for us imo|
|4| Allocates memory from heap at start of program then hands it out using first fit. Supports coalescencing. Non deterministic, but faster than most standard `malloc` and `free`| Seems useful for us since we will have a very simple case of dynamic memory usage where no fragmentation will occur|
|5| Like 4 but supports multiple memory spaces| We only need 1 memory space so not necessary. 

### Scheduling
Threads/Processes are referred to as tasks in all documentation so I will follow that as well. Each task is implemented as a c function that runs forever and never exits. If a task is no longer needed to run it should be deleted rather than exited.
Tasks can be in one of 2 main states, running or not running. When running the processor is executing its code, when it is not running it is dormant waiting to start where it left off in its code.

#### `xTaskCreate()`
`xTaskCreate` is the super complicated function that initializes a task in the main loop. It looks like this
`BaseType_t xTaskCreate( TaskFunction_t pvTaskCode, const char* const pcName, uint16_t usStackDepth, void *pvParameters, UBaseType_t uxPriority, TaskHandle_t *pxCreatedTask);`

|Parameter| Summery |
| - | - |
| pvTaskCode| pointer to the function that implements the task |
| pcName | a name for the task used only in debugging| 
| usStackDepth | each task gets its own stack. This function tells the kernal how large to make the stack. The number isn't the amount of bits, but the number of words the stack can hold. This number will be a guess for us |
|pvParameters | input to task |
|uxPriority| The priority at which the task will execute, where 0 is the lowest priority(number syntax choice)|
|pxCreatedTask| Optional pointer to the task created used for referencing the task. We won't need this so we can just set it to NULL|
|Return value | either pdPASS or pdFAIL |

#### Scheduling Algorithm 
The default scheduling algorithm for FreeRTOS is a round robin system with preemption where low priority tasks get preempted by higher priority tasks.



### Queues
Queues are the primary data structure used for sending data from task to task. Queues are pass by value not by reference which is good for us. Each queue needs to have a data size and a max number of data values that can fit into the queue(the queue length). There is a blocked state that tasks can go into while waiting for a read that will be useful for us. We should consider whether to use multiple queues for the different data sizes or to use one queue of max size.

#### Relevant APIs

##### `xQueueCreate()`
`QueueHandle_t xQueueCreate( UBaseType_t uxQueueLength, UBaseType_t uxItemSize );`
|Parameter | Desc |
| - | - |
|`uxQueueLength`| Max number of items a queue can hold |
| `uxItemSize` | Max size of each data items in bytes |

##### `xQueueSendToBack()`
`BaseType_t xQueueSendToBack( QueueHandle_t xQueue, const void * pvItemToQueue, TickType_t xTicksToWait );`
| Parameter | Desc |
| - | - |
| `xQueue` | The Handle to the queue |
| `pvItemToQueue`| A pointer to the data to be copied to the queue|
| `xTicksToWait` | The amount of time to wait if the queue is full shouldn't come up for us |

##### `xQueueReceive()`
`BaseType_t xQueueReceive( QueueHandle_t xQueue, void * const pvBuffer, TickType_t xTicksToWait );`
| Parameter | Desc |
|-|-|
| `xQueue` | Queue handle |
| `pvBuffer` | A pointer to the memory where the data will be copied |
| `xTicksToWait` | Number of ticks to block for until data is available. portMAX_DELAY will block indefinitely |





