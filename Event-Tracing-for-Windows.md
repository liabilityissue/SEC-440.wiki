* High speed tracing facility built into windows which is using a buffering and logging mechanism implemented directly into the operating system kernel

* Infrastructure for events raised by both user mode and kernel mode components

* Major components:
* * providers - generates etw events
* * controllers - stop/start/configure logging
* * consumers - logging, analyzing, or processing the events
* * sessions - records events from providers

* They can be stored anywhere
* files are stored with the .etl extension

* Commands
* * logman
* * PerfView