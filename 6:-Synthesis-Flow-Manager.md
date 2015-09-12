## `syn`: A Run-in-batch Synthesis Flow Manager ##
### USAGE: ###
`./syn <Depth List> <Width List> <#Write Ports List (Fixed-Switched)> <#Read Ports List (Fixed-Switched)> <Bypass List> <Architecture List>`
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
  * Architecture is one of: REG, XOR, LVTREG, LVTBIN, or LVT1HT.
    * REG   : Register-based multi-ported RAM
    * XOR   : XOR-based multi-ported RAM
    * LVTREG: Register-based LVT multi-ported RAM
    * LVTBIN: Binary-coded I-LVT-based multi-ported RAM
    * LVT1HT: Onehot-coded I-LVT-based multi-ported RAM
### EXAMPLES: ###
  * `./syn 1024 32 1-2 2-2 NON XOR`
    * Synthesis a XOR-based RAM with no bypassing, 1K lines RAM, 32 bits width, 1 fixed / 2 switched write and 2 fixed / 2 switched read ports.
  * `./syn 512,1024 16,32 3,4 2,3 RAW,RDW LVTBIN,LVT1HT`
    * Synthesis LVTBIN & LVT1HT RAM with new data RAW & RDW bypassing, 512 & 1024 lines, 16 & 32 data width, 3 & 4 fixed write ports, 2 & 3 fixed read ports.

The following files and directories will be created after compilation:
  * syn.res : A list of results, each run in a separate line, including: frequency, resources usage, and runtime
  * log/    : Altera's logs and reports
