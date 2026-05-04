# Why are HTTP requests still cached in the local DNS after custom DNS is configured?

Connection multiplexing is used for HTTP requests, which is based on domain name matching. If a connection that points to the same domain name can be reused, the existing connection will be reused. As a result, the custom rule does not take effect.
