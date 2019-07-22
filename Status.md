#### 2019-07-22 Lou Nigra
Modified the use concept and made it user-friendly and release-able
 - Made it compatible with both sharing the maintenance terminal task with other tasks in the main loop ("Round Robin" multi-tasking loop) and pausing loop tasks for dedicated terminal service.
 - Added special command return string so main program can enter and leave dedicated terminal service loop on "mnt" and "exit" commands.
 - Added help in the maintenance console window when starting and when changing modes.
 - Added software detection of SD card to indicate to user if it's not present or failed.
 - Created commented example showing the two ways of using it.

#### 2018-01-22 Lou Nigra
Renamed the project and started over:
 - Removed previous Arduino library program files.
 - Developed a header-based library and example "Maint_dev" using Maint.h.
 - Currently restricted to Teensy "Serial"
    - Different class than Teensy "Serial1", etc and the Atmel 128/328 "Serial"
 - Currently restricted to use in a "round-robin" loop like that of the example.
 - Currently restricted to text-only dump to a dumb terminal (i.e., Serial Monitor).
   - File transfer hangs with current Ruby client.