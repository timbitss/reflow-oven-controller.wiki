The project is arranged into two main directories: [core/Inc](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Inc/) for header files and [core/Src](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/) for source files. The program is divided into modules for code reuse and ease of complexity. The following dependency diagram illustrates the interaction between the main modules, excluding the logging module: 

<p align="center">
  <img src="https://github.com/timbitss/reflow-oven-controller/blob/main/images/reflow_dependencies.png" alt="Module dependencies"/>
</p>

## Table of Contents 
- [Table of Contents](#table-of-contents)
- [Active Objects (active.c)](#active-objects-activec)
  - [OOP in C: Encapsulation & Inheritance](#oop-in-c-encapsulation--inheritance)
  - [Timer Events](#timer-events)
- [UART (uart.c)](#uart-uartc)
- [Console (console.c)](#console-consolec)
- [Command-line Handler (cmd.c)](#command-line-handler-cmdc)
- [MAX31855K Thermocouple Digitizer (MAX31855K.c)](#max31855k-thermocouple-digitizer-max31855kc)
- [PID (pid.c)](#pid-pidc)
- [Reflow Oven Controller (reflow.c)](#reflow-oven-controller-reflowc)
  - [State Machine](#state-machine)
  - [Reflow Phase Data Structure](#reflow-phase-data-structure)
  - [PID Control](#pid-control)
- [Logging (log.c))](#logging-logc)

## Active Objects ([active.c](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/active.c))

The program follows an [event-driven, active object framework](http://www.state-machine.com/doc/AN_Active_Objects_for_Embedded.pdf) developed by Herb Sutter and Dr. Miro Samek to minimize latency. In essence, each active object contains an event queue where events are posted to and an event thread to service received events in a run-to-completion (RTC) manner. When there are no events to process, the active object is considered to be inactive. The main benefits of using active objects over 'naked' threads<sup>1</sup> are the following: 
- Data is fully-encapsulated, thereby avoiding the pitfalls of resource sharing such as deadlock, starvation, priority inversion, etc. 
- Threads communicate with other threads through asynchronous messaging, allowing threads to run independently of each other.
- Threads are designed around a common event loop pattern, reducing program complexity. 

### OOP in C: Encapsulation & Inheritance
The active object module attempts to incorporate OOP principles of encapsulation and inheritance in C. Encapsulation may be observed by using C structures to define classes, **as long as** an object's members are **not** accessed by other objects. Inheritance is slightly more complex. Take a look at the Event base class in [active.h](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Inc/active.h), used for posting events to active objects, shown below:

``` c
typedef struct
{
    Signal sig; // Event signal.
} Event;
``` 
The Event class consists of a single member: the name of the signal. For some active objects, this information is enough to process the event. A command-line handler, however, would require the command-line string along with a command-line event for processing. Indeed, a command-line event class was derived from the base Event class for the [command-line module](#command-line-handler-cmdc):

```c
typedef struct
{
    Event base; // Inherit base event class.

    /* Private attributes */
    char *cmd_line; // Pointer to command string.
} Cmd_Event;
```

Class up and down casting is possible in C. For instance, the command-line event handler named `Cmd_Event_handler` can be passed to an `EventHandler` function pointer, as shown below, with zero problems. This holds true **as long as** the base class is the **first** attribute of a derived class. 

```c
/* Inside active.h */
typedef void (*EventHandler)(Active *const ao, Event const *const evt);

/* Inside cmd.c */
static void Cmd_Event_Handler(Cmd_Active *const ao, Cmd_Event const *const evt)
{
    /* Handle events sent to command-line active objects. */
}
``` 

### Timer Events
Timer events, one-shot or periodic, may also be generated from this module. Timer events are implemented using a 1 s software timer. A timer event is automatically posted to the active object registered to it once the down-counting timer reaches 0. 

<sup>1</sup> See the article [*Prefer Using Active Objects Instead of Naked Threads*](https://www.state-machine.com/doc/Sutter2010a.pdf) by Herb Sutter for more information about active objects.

## UART ([uart.c](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/uart.c))

The UART module configures the UART peripheral for character transmission and reception using interrupts. Specifically, interrupts are enabled for `RXNE` (receive buffer not empty) and `TXE` (transmit buffer empty) flags. 

When the `RXNE` flag is set, the UART ISR copies the received character into a message queue for further processing from the console. Any reception errors (parity, frame overrun, etc.) are recorded in the UART's performance measurements, accessible from the CLI. 

When the `TXE` flag is set, the UART ISR copies a character from the **software** transmit buffer, if non-empty, into the **hardware** transmit buffer. A character may be placed into the **software** transmit buffer by calling `uart_putc()`.

## Console ([console.c](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/console.c))

The console module processes received characters from the UART peripheral following the active object framework. Upon character reception, the console will copy a character from the message queue into a command line buffer. When the user presses the Enter key, the console sends a "command received" event signal along with the command line buffer to the command handler for further processing. The console module also handles character deletion, toggling logging on/off, and character echoing. 

## Command-line Handler ([cmd.c](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/cmd.c))

The command-line handler module process command lines following the active object framework. Clients may register commands to the command-line handler by calling `cmd_register()`. Upon reception of a command line from the console, the command handler will tokenize the command line. 

If the `help` or `?` command was entered, the command handler will print out the help string of each registered command. Likewise, a `<module> <command> help` or `<module> <command> ?` command will display the help string of that particular command. 

If a `<module> pm` command was entered, the command handler will print out the current performance measurements of that particular module. Likewise, a `<module> pm clear` command will clear the performance measurements of that particular module.

Otherwise, the command-line handler will verify that the `<module> <command> [args]` command has been registered and invoke the appropriate callback function, passing along the variable number of arguments.

See the [User Interface](#user-interface) section for more details on the commands available.

## MAX31855K Thermocouple Digitizer ([MAX31855K.c](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/MAX31855K.c))

The MAX31855K thermocouple digitizer module provides an API for reading the K-type thermocouple temperature from a [MAX31855K IC](https://datasheets.maximintegrated.com/en/ds/MAX31855.pdf). 

Reading data from the thermocouple IC may be achieved in SPI RX blocking mode or in SPI DMA non-blocking mode by calling `MAX31855K_RxBlocking()` or `MAX31855K_RxDMA()`, respectively. 

Read errors such as an open thermocouple connection or an "all-zero" reading are recorded. An error can be converted into a character string for logging purposes by calling `MAX31855K_Err_Str()`. 

Users have the option to read the hot-junction (thermocouple) temperature and/or the cold-junction temperature by calling `MAX31855K_Get_HJ()` or `MAX31855K_Get_CJ()`, respectively.  

## PID ([pid.c](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/pid.c))

The PID module is a robust C implementation of a digital PID controller adapted from [Philip Salmony](https://github.com/pms67/PID). The module is relatively straightforward and does not require much explanation. Computations are performed using floating-point values to utilize the STM32's FPU peripheral. Anti-windup measures and controller output saturation are included in the PID algorithm. 

## Reflow Oven Controller ([reflow.c](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/reflow.c))

### State Machine
The reflow oven controller module is the heart of the program. Since the reflow soldering process consists of multiple stages, the reflow oven controller utilizes a state machine. The state diagram is shown below: 

![reflow state diagram](https://github.com/timbitss/reflow-oven-controller/blob/main/images/reflow_state_diagram.png "reflow state diagram")

Notice that each state corresponds to a reflow phase, excluding the reset state. The state machine is implemented in C using a state-transition table as shown below:

```c
/* State-transition table */
static const ReflowAction Reflow_state_table[NUM_REFLOW_STATES][NUM_REFLOW_SIGS] = {
    /*              INIT_SIG,    ENTRY_SIG,    START_REFLOW_SIG,    REACH_TIME_SIG,    REACH_TEMP_SIG,    STOP_REFLOW_SIG */
    /* RESET  	*/ {Reflow_reset_INIT, Reflow_reset_ENTRY, Reflow_reset_START, Reflow_ignore, Reflow_ignore, Reflow_ignore},
    /* PREHEAT 	*/ {Reflow_ignore, Reflow_preheat_ENTRY, Reflow_ignore, Reflow_ignore, Reflow_preheat_REACHTEMP, Reflow_STOP},
    /* SOAK 	*/ {Reflow_ignore, Reflow_soak_ENTRY, Reflow_ignore, Reflow_soak_REACHTIME, Reflow_ignore, Reflow_STOP},
    /* RAMPUP 	*/ {Reflow_ignore, Reflow_rampup_ENTRY, Reflow_ignore, Reflow_ignore, Reflow_rampup_REACHTEMP, Reflow_STOP},
    /* PEAK 	*/ {Reflow_ignore, Reflow_peak_ENTRY, Reflow_ignore, Reflow_peak_REACHTIME, Reflow_ignore, Reflow_STOP},
    /* COOLDOWN */ {Reflow_ignore, Reflow_cooldown_ENTRY, Reflow_ignore, Reflow_ignore, Reflow_cooldown_REACHTEMP, Reflow_STOP}};
```
Entries in the state-transition table correspond to callback function pointers that represent event actions. When an event occurs in a particular state, the appropriate callback function is invoked to process the event. Some events are ignored, as indicated by the `Reflow_ignore` function name. For further details on state machine implementation, check out Dr. Miro Samek's [lecture series on state machines](https://youtube.com/playlist?list=PLPW8O6W-1chxym7TgIPV9k5E8YJtSBToI).

### Reflow Phase Data Structure

The Reflow_Phase structure, as shown below, was created to control the setpoint (SP) oven temperature. Since the objective of the pre-heat, ramp-up, and cooldown phases is to attain a specific temperature as **quickly** as possible, they are defined as a `REACHTEMP` phase type with a corresponding 'reach temperature'. Since the objective of the soak and peak/dwell phases is to reach a certain temperature as **slowly** as possible, they are defined as a `REACHTIME` phase type with a corresponding 'reach time' and 'reach temperature'.  

A transition action is taken from a `REACHTEMP` phase once its 'reach temperature' has reached. Likewise, a transition action is taken from a `REACHTIME` phases once its 'reach time' has reached.

```c
/* Reflow profile phase characteristic. */
typedef struct
{
    enum
    {
        REACHTEMP,      // Attain a specific temperature with maximum gradient.
        REACHTIME,      // Run profile element for specified time.
    } const phase_type; // REACHTEMP or REACHTIME

    uint32_t reach_temp;
    uint32_t reach_time;
} Reflow_Phase;
```

### PID Control
The function `reflow_pid_iteration()` is executed every sampling period when the reflow process is active. The function accomplishes these tasks:

1. Read the oven temperature.
2. Check the current phase of the reflow process. 
3. If the current phase is of type `REACHTEMP`, check if the oven temperature has reached the phase's reach temperature. If so, signal the state machine to move to the next state. Otherwise, the phase is of type `REACHTIME`. Therefore, increment the setpoint by a stepsize calculated from the phase's reach temperature and reach time.
4. Calculate the next PID control signal using `PID_Calculate()` from the [PID module](#pid-pidc).
5. Update the PWM duty cycle.
6. Log information for the real-time plotter.

## Logging ([log.c]((https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Src/active.c)))
Logging information is an essential feature of embedded applications. This custom logging module was inspired by logging modules from the [ESP-IDF](https://github.com/espressif/esp-idf/tree/master/components/log) and by [Gene Schroeder](https://github.com/g-schro/mcu-class-1-code/blob/master/modules/log/log.c). The module contains the following features: 
- Logging levels at both the module and global scope.
- Millisecond-resolution time stamps.
- `printf`-style formatting.
- A [lightweight printf module](https://github.com/mpaland/printf) provided by Marco Paland.
- Configurable logging level text colours.
- A general-purpose assertion macro. 
- Toggling logging on and off.

Modules that use the logging module must define a unique tag string with static lifetime. E.g.

`static const char *TAG = "REFLOW"`

To send a log message, use one of the run-time macros: `LOGE()`, `LOGW()`, `LOGI()`,
`LOGD()`, or `LOGV()`. E.g.

`LOGI(TAG, "Reflow temperature %.2f deg C", oven_temp)` 

The logging levels, enumerated as `log_level_t`, are described below: 
- `LOG_ERROR`: Critical errors, software module can not recover on its own.
- `LOG_WARNING`: Error conditions from which recovery measures have been taken.
- `LOG_INFO`: Information messages which describe normal flow of events.
- `LOG_DEBUG`: Extra information which is not necessary for normal use (values, pointers, sizes, etc).
- `LOG_VERBOSE`: Bigger chunks of debugging information, or frequent messages which can potentially flood the output.

To adjust the toggle logging button, edit the `LOG_TOGGLE_CHAR` macro in the [log.h](https://github.com/timbitss/reflow-oven-controller/blob/main/Core/Inc/log.h) file. 