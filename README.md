Quick benign code that replicates techniques that I usually see in malware: 
* It checks if the payload exists in the registry.
* If it does not, it saves a shellcode to the registry and establishes persistent execution via a LNK file in the Startup folder.
* If the shellcode exists in the expected registry location, it reads the shellcode and executes it.
