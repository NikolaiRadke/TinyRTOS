# TinyRTOS V1.6.0

Cooperative task scheduler with resource locks for classic ATtiny and ATmega AVR MCUs.

## Requirements

- ATTinyCore (Spence Konde) for classic ATtiny MCUs
- megaTinyCore (Spence Konde) for tinyAVR 0/1/2-series MCUs
- Arduino AVR Core for ATmega MCUs (including experimental ATmega2560 support)
- Board setting: millis()/micros() : Enabled

## API

| Function | Description |
|---|---|
| `rtos_add_task(func)` | Register a task (before `rtos_run()`) |
| `rtos_run()` | Start the scheduler |
| `rtos_yield()` | Yield the CPU cooperatively |
| `rtos_delay(ms)` | Wait and yield during the delay |
| `rtos_lock(lock)` | Lock a shared resource – waits if already in use |
| `rtos_unlock(lock)` | Release the lock |


## Rules

1. Prefer `rtos_delay()` over `delay()` – both let other tasks run, but only `rtos_delay()` lets the CPU sleep. `delayMicroseconds()` and `_delay_ms()` still block, and so does `delay()` on megaTinyCore (tinyAVR 0/1/2)
2. No long loops without `rtos_yield()` in between
3. Never call `rtos_yield()` from an ISR or with interrupts disabled, it always returns with interrupts enabled
4. Always call `rtos_unlock()` – a missing unlock blocks the other task forever.
5. Tasks must be infinite loops – returning causes undefined behavior

## License

Apache 2.0
