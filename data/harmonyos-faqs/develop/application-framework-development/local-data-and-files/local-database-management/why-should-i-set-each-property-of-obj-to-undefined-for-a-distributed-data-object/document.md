# Why should I set each property of obj to undefined for a distributed data object?

During networking of distributed data objects, if the data of the two objects with the same session ID is inconsistent, data will be synced with the object that was added to the network later. When the attribute value of a new object is **undefined**, the system retains the corresponding attribute value of the old object and receives the existing data.
