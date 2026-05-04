# Which has a higher priority, the main thread or child thread? What are their task execution policies?

The main thread, serving as the UI thread, has the highest priority. During high load, higher-priority threads execute faster, while during low load, execution pace is similar across all threads regardless of priority.

The scheduling of child threads can be affected by priority settings and task priorities.
