# What is the purpose of the .har file generated after an HSP is compiled?

After an HSP is compiled, .hsp and .har files are generated. The .hsp file is used for installation, while the .har file only exposes the APIs and does not contain the actual implementation.

The header files for the methods exported from the HSP are located in the .har file, while their implementations are in the .hsp file.
