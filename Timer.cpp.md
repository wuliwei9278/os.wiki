At a glance, timer.cpp has many dependencies. The core of them are bcm2835.h and interrupt.h.

![](http://weidongguo.github.io/circle/timer_8cpp__incl.png)

## Usage

To initialize a timer object, you need to pass it a pointer to an interrupt system 

    CTimer m_Timer(pInterruptSystem);

where `pInterruptSystem` is a pointer to a `CInterruptSystem` 

The core feature of which is to set up a callback that will be triggered after some seconds specified by the user.

    m_Timer.StartKernelTimer (15 * HZ, TimerHandler);

where `HZ` is the number of ticks per seconds,
and the `TimerHandler` has the function signature of 

    TimerHandler (unsigned hTimer, void *pParam, void *pContext)
******

It can also work like a clock. That is, we can set the time by passing it a Unix Timestamp, which is seconds since 1/1/1970 00:00

    boolean SetTime (unsigned nTime, boolean bLocal = TRUE);
and we can query the time later by using

    m_Timer.GetTime()

which returns a Unix Timestamp

or

    m_Timer. GetTimeString()
which returns a human readable string.

## Iceberg Underwater

- TODO
