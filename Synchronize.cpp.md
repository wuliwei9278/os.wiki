## Usage 
- There are **two** major functions for the purpose of synchronization

  1. `EnterCritical(unsigned nTargetLevel)`
  2. `LeaveCritical()`

- Above two functions must be called in pairs

- `nTargetLevel` has three levels

  - ```c
    // Line 33 in synchronize.h
    #define TASK_LEVEL		0		// IRQs and FIQs enabled
    #define IRQ_LEVEL		1		// IRQs disabled, FIQs enabled
    #define FIQ_LEVEL		2		// IRQs and FIQs disabled
    ```

  - `FIQ_LEVEL` considered as a higher priority interrupt (usually treated as non-maskable interrupt by other external devices, but it is maskable for arm cpu)

- `EnterCritical` can be invoked in a nested way

  - ```c
      // TASK_LEVEL , allow both FIQs & IRQs, no synchronization
      EnterCritical(IRQ_LEVEL);
      	// allow FIQS & no IRQs
      	EnterCirtical(FIQ_LEVEL);
      		// No FIQs & No IRQs
      		// No FIQs & No IRQs
      	LeaveCritical();
          // allow FIQS & no IRQs
      LeaveCritical();
      // TASK_LEVEL , allow both FIQs & IRQs, no synchronization
      ```
## Iceberg Underwater

- Todo
- [FIQ Explanation from Stack Overflow](http://stackoverflow.com/questions/973933/what-is-the-difference-between-fiq-and-irq-interrupt-system)