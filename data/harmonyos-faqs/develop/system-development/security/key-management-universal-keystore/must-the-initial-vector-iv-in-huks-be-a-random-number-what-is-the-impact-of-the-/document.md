# Must the initial vector (IV) in HUKS be a random number? What is the impact of the IV on the key generated?

To ensure the semantic security of keys, the IV must be a random number, and the method for generating a random number must be unpredictable. When a key is generated in HUKS, **HUKS\_TAG\_IV** is optional. During encryption and decryption, **HUKS\_TAG\_IV** is mandatory when specific parameters are set.
