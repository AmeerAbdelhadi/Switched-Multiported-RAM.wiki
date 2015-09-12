## `sim`: A Run-in-batch Simulation Flow Manager ##

### USAGE: ###
> `./sim <Depth List> <Width List> <#Write Ports List (Fixed-Switched)> <#Read Ports List (Fixed-Switched)> <Bypass List> <#Cycles> [verbose]`

  * Use a comma delimited list.
    * No spaces.
    * May be surrounded by any brackets (), [], {}, or <>.
  * RAM depth, data width, and simulation cycles are positive integers.
  * Numbers of read and write ports are:
    * Pairs of "fixed-switched" port numbers delimited with hyphen "-", or,
    * Fixed port number only, if switched ports are not required.
      * numbers of read/write ports are integers.
      * #switched\_read\_ports  < =  #fixed\_read\_ports
  * Bypassing type is one of: NON, WAW, RAW, or RDW.
    * NON: No bypassing logic
    * WAW: Allow Write-After-Write
    * RAW: new data for Read-after-Write
    * RDW: new data for Read-During-Write
  * "verbose" is an optional argument; use if verbosed logging is required

### EXAMPLES: ###
  * `./sim 1024 32 1-2 2-2 NON 1000000 verbose`
    * Simulate 1M cycles of a 1K lines RAM, 32 bits width, 1 fixed / 2 switched write & 2 fixed / 2 switched read ports, no bypassing, verbose logging,
  * `./sim 512,1024 8,16,32 2,3,4 1,2,3,4 RAW 1000000`
    * Simulate 1M cycles of RAMs with 512 or 1024 lines, 8, 16, or 32 bits width, 2,3, or 4 fixed write ports, 1,2,3, or 4 fixed read ports, with RAW bypass.

The following files and directories will be created after simulation :
  * sim.res : A list of simulation results, each run in a separate line, including all design styles.
