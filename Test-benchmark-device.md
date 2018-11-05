Test device should allow to make calls on selected attributes, commands and pipes. These calls should be counted to allow for making benchmark. Counting results should be provided as dedicated attributes.

Benchmark calls interface:
* attr BenchmarkScalarAttribute, default type DevDouble
* attr BenchmarkSpectrumAttribute, default type DevDouble
* attr BenchmarkImageAttribute, default type DevDouble
* pipe BenchmarkPipe, 
* command void BenchmarkCommand(void)
* command void SetSpectrumSize(DevLong)
* command void SetImageSize(DeVarLong)

Benchmark results:

