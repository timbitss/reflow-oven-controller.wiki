The project is arranged into two main directories: [core/Inc](Core/Inc/) for header files and [core/Src](Core/Src/) for source files. The program is divided into modules for code reuse and ease of complexity. The following dependency diagram illustrates the interaction between the main modules, excluding the logging module: 

<p align="center">
  <img src="https://github.com/timbitss/reflow-oven-controller/blob/main/images/reflow_dependencies.png" alt="Module dependencies"/>
</p>

The main modules of the system are described in the following sections.

### UART ([uart.c](Core/Src/uart.c))

The UART module configures the UART peripheral for character transmission and reception using interrupts. Specifically, interrupts are enabled for `RXNE` (receive buffer not empty) and `TXE` (transmit buffer empty) flags. 

When the `RXNE` flag is set, the UART ISR copies the received character into a message queue for further processing from the console. Any reception errors (parity, frame overrun, etc.) are recorded in the UART's performance measurements, accessible from the CLI. 

When the `TXE` flag is set, the UART ISR copies a character from the **software** transmit buffer, if non-empty, into the **hardware** transmit buffer. A character may be placed into the **software** transmit buffer by calling `uart_putc()`.

### Console ([console.c](Core/Src/console.c))

The console module processes received characters from the UART peripheral following the active object framework. Upon character reception, the console will copy a character from the message queue into a command line buffer. When the user presses the Enter key, the console sends a "command received" event signal along with the command line buffer to the command handler for further processing. The console module also handles character deletion, toggling logging on/off, and character echoing. 

### Command Handler ([cmd.c](Core/Src/cmd.c))

The command handler module process command lines following the active object framework. Clients may register commands to the command handler by calling `cmd_register()`. Upon reception of a command line from the console, the command handler will tokenize the command line. 

If the `help` or `?` command was entered, the command handler will print out the help string of each registered command. Likewise, a `<module> <command> help` or `<module> <command> ?` command will display the help string of that particular command. 

If a `<module> pm` command was entered, the command handler will print out the current performance measurements of that particular module. Likewise, a `<module> pm clear` command will clear the performance measurements of that particular module.

Otherwise, the command handler will verify that the `<module> <command> [args]` command has been registered and invoke the appropriate callback function, passing along the variable number of arguments.

See the [User Interface](#user-interface) section for more details on the commands available.

### MAX31855K Thermocouple Digitizer ([MAX31855K.c](Core/Src/MAX31855K.c))

The MAX31855K thermocouple digitizer module provides an API for reading the K-type thermocouple temperature from a [MAX31855K IC](https://datasheets.maximintegrated.com/en/ds/MAX31855.pdf). 

Reading data from the thermocouple IC may be achieved in SPI RX blocking mode or in SPI DMA non-blocking mode by calling `MAX31855K_RxBlocking()` or `MAX31855K_RxDMA()`, respectively. 

Read errors such as an open thermocouple connection or an "all-zero" reading are recorded. An error can be converted into a character string for logging purposes by calling `MAX31855K_Err_Str()`. 

Users have the option to read the hot-junction (thermocouple) temperature and/or the cold-junction temperature by calling `MAX31855K_Get_HJ()` or `MAX31855K_Get_CJ()`, respectively.  

### PID Controller ([pid.c](Core/Src/pid.c))

The PID controller module is a robust C implementation of a digital PID controller adapted from [Philip Salmony](https://github.com/pms67/PID). The module is relatively straightforward and does not require much explanation. Computations are performed using floating-point values to utilize the STM32's FPU peripheral. Anti-windup measures and controller output saturation are included in the PID algorithm. 

### Reflow Oven Controller ([reflow.c](Core/Src/reflow.c))

The reflow oven controller module is the heart of the program. Since the reflow soldering process consists of multiple stages, the reflow oven controller contains a state machine. The state diagram is shown below: 

![reflow state diagram](https://github.com/timbitss/reflow-oven-controller/blob/main/images/reflow_state_diagram.png "reflow state diagram")

The state machine is implemented in C using a state-transition table as shown below:

``` C
/* State machine table */
static const ReflowAction Reflow_state_table[NUM_REFLOW_STATES][NUM_REFLOW_SIGS] = {
    /*              INIT_SIG,    ENTRY_SIG,    START_REFLOW_SIG,    REACH_TIME_SIG,    REACH_TEMP_SIG,    STOP_REFLOW_SIG */
    /* RESET  	*/ {Reflow_reset_INIT, Reflow_reset_ENTRY, Reflow_reset_START, Reflow_ignore, Reflow_ignore, Reflow_ignore},
    /* PREHEAT 	*/ {Reflow_ignore, Reflow_preheat_ENTRY, Reflow_ignore, Reflow_ignore, Reflow_preheat_REACHTEMP, Reflow_STOP},
    /* SOAK 	*/ {Reflow_ignore, Reflow_soak_ENTRY, Reflow_ignore, Reflow_soak_REACHTIME, Reflow_ignore, Reflow_STOP},
    /* RAMPUP 	*/ {Reflow_ignore, Reflow_rampup_ENTRY, Reflow_ignore, Reflow_ignore, Reflow_rampup_REACHTEMP, Reflow_STOP},
    /* PEAK 	*/ {Reflow_ignore, Reflow_peak_ENTRY, Reflow_ignore, Reflow_peak_REACHTIME, Reflow_ignore, Reflow_STOP},
    /* COOLDOWN */ {Reflow_ignore, Reflow_cooldown_ENTRY, Reflow_ignore, Reflow_ignore, Reflow_cooldown_REACHTEMP, Reflow_STOP}};
```



 For further details on state machine implementation, check out Dr. Miro Samek's [lecture series on state machines](https://youtube.com/playlist?list=PLPW8O6W-1chxym7TgIPV9k5E8YJtSBToI).

