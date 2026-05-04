# Can an application manage the background I/O task pool? Is any open API provided for management?

1\. The number of background TaskPool threads is determined by the load and hardware and cannot be directly managed. You can use the serial queue and task group for task management.

2\. The I/O task pool is scheduled at the bottom layer and cannot be managed by an application.
