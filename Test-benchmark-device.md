Test device should allow to make calls on selected attributes, commands and pipes. These calls should be counted to allow for making benchmark. Counting results should be provided as dedicated attributes.

## Benchmark calls related interface:
### Attributes:
* BenchmarkScalarAttribute, _DevDouble_
* BenchmarkSpectrumAttribute, _DevDouble_
* BenchmarkImageAttribute, _DevDouble_
### Pipes:
* pipe BenchmarkPipe,
### Command: 
* _void_ BenchmarkCommand(_void_)
* _void_ SetSpectrumSize(_DevLong_)
* _void_ SetImageSize(_DevVarLong_)

## Benchmark results related interface:
### Attributes:
* AlwaysExecutedHookCount, DevLong, number of always_executed_hook calls since ResetCounters
* ReadAttributeHardwareCount, DevLong, 
* WriteAttributeCounterCount, DevLong
* ScalarReadsCount, DevLong
* SpectrumReadsCount, DevLong
* ImageReadsCount, DevLong
* ScalarWritesCount, DevLong
* SpectrumWritesCount, DevLong
* CommandCallsCount, DevLong
* TimeSinceReset, DevDouble, [seconds]
### Commands:
* _void_ ResetCounters(_void_), resets all counters and timer

