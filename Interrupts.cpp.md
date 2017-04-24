### Definition
- IRQ: an interrupt request (or IRQ) is a hardware signal sent to the processor that temporarily stops a running program and allows a special program, an interrupt handler, to run instead. Hardware interrupts are used to handle events such as receiving data from a modem or network card, key presses, or mouse movements.
- FIQ: an FIQ is just a higher priority interrupt request, that is prioritized by disabling IRQ and other FIQ handlers during request servicing. Therefore, no other interrupts can occur during the processing of the active FIQ interrupt. The opposite is not true - the IRQ does not mask FIQs and so the FIQ handler (if used) can interrupt the IRQ. 
- not sure on doorbells and mailboxes, those are interrupts on ARM_IC_BASE



### General Information on interrupts
#### The ARM processor gets three types of interrupts:
1. Interrupts from ARM specific peripherals.
2. Interrupts from GPU peripherals.
3. Special events interrupts. 

#### The ARM specific interrupts are:
- One timer.
- One Mailbox.
- Two Doorbells.
- Two GPU halted interrupts.
- Two Address/access error interrupt

### list of headers files related to interrupts
- __bcm2835int.h__ (this is a file to specify the list of all IRQs and FIQs)
There are 64 IRQs and some are from peripherals and others are not.
There are 72 FIQs.
- __bcm2835.h__ (important part is on Interrupt Controller)
```
#define ARM_IC_BASE		(ARM_IO_BASE + 0xB000)

// The basic pending register shows which basic interrupts are pending
// all the pending registers are read-only. 
#define ARM_IC_IRQ_BASIC_PENDING  (ARM_IC_BASE + 0x200) 

// ARM_IRQ1 (31:0)
#define ARM_IC_IRQ_PENDING_1	  (ARM_IC_BASE + 0x204)

// ARM_IRQ2 (63:32)
#define ARM_IC_IRQ_PENDING_2	  (ARM_IC_BASE + 0x208)

// The FIQ register control which interrupt source can generate a FIQ to the ARM. Only a single
// interrupt can be selected. Bit 7 is FIQ enable. Set this bit to 1 to enable FIQ generation. 
// Bit 6:0 to Select FIQ Source, only 0 to 71 can be used as stated in __bcm2835int.h__
#define ARM_IC_FIQ_CONTROL	      (ARM_IC_BASE + 0x20C)

// Set to enable IRQ source 31:0 (See IRQ table above in bcm2835int.h), Writing a 1 to a bit will 
// set the corresponding IRQ enable bit. All other IRQ enable bits are unaffected. Only bits which // are enabled can be seen in the interrupt pending registers. 
#define ARM_IC_ENABLE_IRQS_1	  (ARM_IC_BASE + 0x210)

// Similarly, set to enable IRQ source 63:32 
#define ARM_IC_ENABLE_IRQS_2	  (ARM_IC_BASE + 0x214)

// Similary for basic IRQs
#define ARM_IC_ENABLE_BASIC_IRQS  (ARM_IC_BASE + 0x218)

// reverse way: set particular bit to 1 to disable
#define ARM_IC_DISABLE_IRQS_1	  (ARM_IC_BASE + 0x21C)
#define ARM_IC_DISABLE_IRQS_2	  (ARM_IC_BASE + 0x220)
#define ARM_IC_DISABLE_BASIC_IRQS (ARM_IC_BASE + 0x224)
```

- __synchronize.h__
1. `PeripheralEntry()` and `PeripheralExit()`
2. `SyncDataAndInstructionCache()`

- __exceptionstub.h__ (related to exception.h and exceptionhandler.h)
1. ARM_EXCEPTION_TABLE_BASE
```
#define ARM_EXCEPTION_TABLE_BASE	0x00000004
```
2. `#define ARM_DISTANCE(from, to)		((u32 *) &(to) - (u32 *) &(from) - 2)`
3. `#define ARM_OPCODE_BRANCH(distance)	(0xEA000000 | (distance))`
4. to understand more on ARM architecture
http://users.ece.utexas.edu/~valvano/EE345M/Arm_EE382N_4.pdf
5. very difficult to understand the implmentation in exceptionstub.S
6. `FIQData` is used to actually implment the interrupt mechanism in assembly code, and one only need to specify in C the `FIQData.pHandler` and `FIQData.pParam`. That is why to use ConnectIRQ and ConnectFIQ, the only parameters to pass is which interrupt to use and how to handle the interrupt and parameters required by the interrupt handler.
7.
```
struct TExceptionTable
{
	//u32 Reset;
	u32 UndefinedInstruction;
	u32 SupervisorCall;
	u32 PrefetchAbort;
	u32 DataAbort;
	u32 Unused;
	u32 IRQ;
	u32 FIQ;
};

#define ARM_EXCEPTION_TABLE_BASE	0x00000004
```


- __memio.h__
1. inline functions read32, write32 are used everywhere to read from and write to from a particular register (of course in this context registers related to IRQ and FIQ)

- __sysconfig.h__
1. page size, kernel size, number of cores, RAM and GPU mem size
2. kernel interrupt stack we learnt in class actually contains MEM_ABORT_STACK, MEM_IRQ_STACK and MEM_FIQ_STACK

# Interface Provided By interrupt.h
## Illustrations on how to use those functions
1. first to use, one need to construct the object using `CInterruptSystem (void)`, then initialize it by calling function `boolean Initialize (void)`
2. to get the pointer of the object you last created, call `static CInterruptSystem *Get (void)`
3. to disable FIQ completely, use `static void DisableFIQ (void)`
4. to enable a specfic FIQ, use `static void EnableFIQ (unsigned nFIQ)`, and one should refer the table to find the nFIQ corresponding to that particular FIQ
5. similarly, to enable a specfic IRQ, use `static void EnableIRQ (unsigned nIRQ)`, nIRQ specify which IRQ one wishes to enable. and use `static void DisableIRQ (unsigned nIRQ)` to specify which IRQ to disable (I suppose the reasoning is that FIQ can be completely shut off but IRQ cannot and shouldn't)
6. after an interrupt, if it is IRQ, use `void ConnectIRQ (unsigned nIRQ, TIRQHandler *pHandler, void *pParam)` to ask the hardware to handle the interrupt. One only needs to pass which interrupt this is and function pointer on how to handle the interrupt and parameters required by the interrupt handler.
7. after calling ConnectIRQ, call `void DisconnectIRQ (unsigned nIRQ)` to delete the interrupt handler and parameters associated with it. If DisableIRQ is not called, it will be saved into private variable `TIRQHandler *m_apIRQHandler[IRQ_LINES]` and `void *m_pParam[IRQ_LINES]` and can also be accessed by a private method. So make sure to disconnect after connect a particular interrupt.  
7. similarly for `void ConnectFIQ (unsigned nFIQ, TFIQHandler *pHandler, void *pParam)` and `void DisconnectFIQ (void)`, the only difference is between IRQ and FIQ
8. `static void InterruptHandler (void)` handles all the pending IRQ on the three registers: ARM_IC_IRQ_BASIC_PENDING, ARM_IC_IRQ_PENDING_1 and ARM_IC_IRQ_PENDING_2 introduced earlier. i think this is for those interrupts happen while interrupt is being handled so the machine will set bit 1 to those pending IRQs. There is not register for pending FIQ, I suspect FIQs will not be pending because they always have higher priority than IRQ.

### understanding interrupt.h
- unsigned really is a shorthand for unsigned int, nIRQ and nFIQ is used to specify which IRQ and which FIQ
- function pointer to understand `typedef void TIRQHandler (void *pParam);`: http://stackoverflow.com/questions/4295432/typedef-function-pointer 
- `#define IRQ_LINES		(ARM_IRQS_PER_REG * 2 + 8)` so IRQ_LINES = 72.

### understanding interrupt.cpp 
- use right-to-left associativity to understand `#define ARM_IC_IRQ_PENDING(irq)`
- read32, write32 provided by memio.h to read from and write to a register given its physical address
- `TIRQHandler	*m_apIRQHandler[IRQ_LINES]`
- still working on this part