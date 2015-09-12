All **.v &**.vh files in this package should be copied into your work directory. Copy the following instantiation into your Verilog design, change parameters and connectivity to fit your design.

```
// instantiate a multiported-RAM
mpram #(
  // parameters
  .MEMD (MEMD ), // positive integer: memory depth
  .DATW (DATW ), // positive integer: data width
  .nRPF (nRPF ), // positive integer: number of fixed (simple) read  ports (nRPF>=1              )
  .nWPF (nWPF ), // positive integer: number of fixed (simple) write ports (nWPF>=0              )
  .nRPS (nRPS ), // positive integer: number of switched       read  ports (nRPS<=nRPF           )
  .nWPS (nWPS ), // positive integer: number of switched       write ports (nWPS>=0; nWPF+nWPS>=1)
  .ARCH (ARCH ), // string: multi-port RAM architecture:
                 //   "AUTO"  : Choose automatically
                 //   "REG"   : Register-based
                 //   "XOR"   : XOR-based
                 //   "LVTREG": Register-based LVT
                 //   "LVTBIN": Binary-coded I-LVT-based
                 //   "LVT1HT": Onehot-coded I-LVT-based
  .BYPS (BYPS ), // string: Bypassing type:
                 //   "WAW": Allow Write-After-Write
                 //   "RAW": New data for Read-after-Write
                 //   "RDW": New data for Read-During-Write
  .FILE (""  )   // text: initialization file, optional
) mpram_inst (
  // ports
  .clk  (clk  ), // clock                                                          - input 
  .rdWr (rdWr ), // switch read/write (write is active low)                        - input 
  .WEnb (WEnb ), // write enables   - packed from nWPF fixed & nWPS switched ports - input : [            (nWPF+nWPS)-1:0]
  .WAddr(WAddr), // write addresses - packed from nWPF fixed & nWPS switched ports - input : [`log2(MEMD)*(nWPF+nWPS)-1:0]
  .WData(WData), // write data      - packed from nWPF fixed & nWPS switched ports - input : [DATW       *(nWPF+nWPS)-1:0]
  .RAddr(RAddr), // read  addresses - packed from nRPF fixed & nRPS switched ports - input : [`log2(MEMD)*(nRPF+nRPS)-1:0]
  .RData(RData)  // read  data      - packed from nRPF fixed & nRPS switched ports - output: [DATW       *(nRPF+nRPS)-1:0]
);
```
