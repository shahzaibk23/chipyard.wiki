_Config #01: Quad Core_
```scala
class QuadRocketConfigFPGA extends Config(
  new WithArtyTweaks ++
  new freechips.rocketchip.subsystem.WithNBigCores(4) ++    // quad-core (4 RocketTiles)
  new chipyard.config.AbstractConfig)
```
Make command
```bash
make SUB_PROJECT=arty CONFIG=QuadRocketConfigFPGA bitstream
```

**Status**: _FAIL_

**Reason**: FPGA Board doesn't have enough cells as required by the design

**Error Log:**

_vivado.log_
```
Phase 1.2 IO Placement/ Clock Placement/ Build Placer Device
ERROR: [Place 30-640] Place Check : This design requires more Register as Flip Flop cells than are available in the target device. This design requires 66049 of such cell types but only 41600 compatible sites are available in the target device. Please analyze your synthesis results and constraints to ensure the design is mapped to Xilinx primitives as expected. If so, please consider targeting a larger device.
```

**Cell Requirement**
```
Report Instance Areas: 
+------+--------------------------------------------------------------------+--------------------------------------------------+-------+
|      |Instance                                                            |Module                                            |Cells  |
+------+--------------------------------------------------------------------+--------------------------------------------------+-------+
|12    |  chiptop                                                           |ChipTop                                           | 309459|
+------+--------------------------------------------------------------------+--------------------------------------------------+-------+
