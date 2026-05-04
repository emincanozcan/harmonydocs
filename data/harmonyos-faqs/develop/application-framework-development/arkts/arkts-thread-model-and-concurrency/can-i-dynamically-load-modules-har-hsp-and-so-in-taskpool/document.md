# Can I dynamically load modules (HAR, HSP, and SO) in TaskPool?

TaskPool provides the same dynamic loading capability as the main thread. However, after a TaskPool thread is loaded, it cannot be reused by the main thread due to modular thread isolation.
