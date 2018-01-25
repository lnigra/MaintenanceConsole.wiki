#### 2018-01-22 Lou Nigra
Renamed the project and started over:
 - Removed previous Arduino library program files.
 - Developed a header-based library and example "Maint_dev" using Maint.h.
 - Currently restricted to Teensy "Serial"
    - Different class than Teensy "Serial1", etc and the Atmel 128/328 "Serial"
 - Currently restricted to use in a "round-robin" loop like that of the example.
 - Currently restricted to text-only dump to a dumb terminal (i.e., Serial Monitor).
   - File transfer hangs with current Ruby client.