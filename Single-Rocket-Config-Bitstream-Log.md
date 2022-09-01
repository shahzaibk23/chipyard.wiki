_Config #03: Single Core_
```scala
class SingleRocketConfigFPGA extends Config(
  new WithArtyTweaks ++
  new freechips.rocketchip.subsystem.WithNBigCores(1) ++    // single-core (1 RocketTiles)
  new chipyard.config.AbstractConfig)
```
Make command
```bash
make SUB_PROJECT=arty CONFIG=SingleRocketConfigFPGA bitstream
```

**Status**: _FAIL_

**Reason**: FPGA Board doesn't have enough cells as required by the design

**Error Log:**

_vivado.log_
```
Phase 1.2 IO Placement/ Clock Placement/ Build Placer Device
ERROR: [Place 30-640] Place Check : This design requires more Slice LUTs cells than are available in the target device. This design requires 152386 of such cell types but only 20800 compatible sites are available in the target device. Please analyze your synthesis results and constraints to ensure the design is mapped to Xilinx primitives as expected. If so, please consider targeting a larger device. Please set tcl parameter "drc.disableLUTOverUtilError" to 1 to change this error to warning.
```

**Cell Requirement**
```
Report Instance Areas: 
+------+--------------------------------------------------------------------+--------------------------------------------------+-------+
|      |Instance                                                            |Module                                            |Cells  |
+------+--------------------------------------------------------------------+--------------------------------------------------+-------+
|12    |  chiptop                                                           |ChipTop                                           | 141017|
+------+--------------------------------------------------------------------+--------------------------------------------------+-------+
