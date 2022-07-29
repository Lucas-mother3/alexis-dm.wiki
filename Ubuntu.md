This script works properly in Ubuntu 22.04 LTS (Jammy Jellyfish) with a minor issue.


The script was tested, before and after the rewrite.

- Before the rewrite
  - VNC sessions works as expected, but with a little caveat or running the executables directly with the `-xstartup` option. 
  - XSDL sessions works as expected. 

- After the rewrite
  - VNC sessions works as expected, but with a little caveat or running the executables directly with the `-xstartup` option.
  - (2022.07) XSDL sessions will exit to the terminal instead, and will be fixed in 2022.07.1.