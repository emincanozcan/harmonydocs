# Will performance be compromised by inter-thread communication of JS objects that depends on serialization?

Inter-thread communication relies on serialization and deserialization, with the required time proportional to the data volume. To optimize performance, control the amount of data transmitted or use an ArrayBuffer or SharedArrayBuffer for transfer and sharing.
