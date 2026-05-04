# Will the underlying system disable the socket connection if the network is unstable?

**Symptom**

Will the underlying system disable the socket connection if the network is unstable?

**Solution**

When the network is unstable (specifically, the network encounters intermittent disconnections), the underlying system will disconnect the socket connection and close the socket port without waiting for a timeout response.
