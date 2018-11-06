Test device should allow to make calls on selected attributes, commands and pipes. These calls should be counted to allow for making benchmark. Counting results should be provided as dedicated attributes.

## Benchmark calls related interface:
### Attributes:
* BenchmarkScalarAttribute, _DevDouble_,
* BenchmarkSpectrumAttribute, _DevDouble_,
* BenchmarkImageAttribute, _DevDouble_,
### Pipes:
* pipe BenchmarkPipe,
### Command: 
* _void_ BenchmarkCommand(_void_),
* _void_ SetSpectrumSize(_DevLong_),
* _void_ SetImageSize(_DevVarLong_),

## Benchmark results related interface:
### Attributes:
* AlwaysExecutedHookCount, _DevLong_, number of always_executed_hook calls since ResetCounters
* ReadAttributeHardwareCount, _DevLong_, 
* WriteAttributeCounterCount, _DevLong_,
* ScalarReadsCount, _DevLong_,
* SpectrumReadsCount, _DevLong_,
* ImageReadsCount, _DevLong_,
* ScalarWritesCount, _DevLong_,
* SpectrumWritesCount, _DevLong_,
* CommandCallsCount, _DevLong_,
* TimeSinceReset, _DevDouble_, [seconds]
### Commands:
* _void_ ResetCounters(_void_), resets all counters and timer

