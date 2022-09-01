Clone Chipyard
```bash
git clone https://github.com/shahzaibk23/chipyard/
```
Setup Chipyard
```bash
cd chipyard
./scripts/init-submodules-no-riscv-tools.sh
./scripts/build-toolchains.sh esp-tools

source env.sh

cd generators/gemmini
git fetch && git checkout v0.6.4
git submodule update

cd -
cd toolchains/esp-tools/riscv-isa-sim/build
git fetch && git checkout 090e82c473fd28b4eb2011ffcd771ead6076faab
make && make install
```

To Generate Bitstream
```bash
cd chipyard
./scripts/init-fpga.sh
source env.sh
cd fpga
make SUB_PROJECT=arty CONFIG=GemminiCustomConfig bitstream
```

**Status**: _FAIL_

**Reason**: FPGA Board doesn't have enough cells as required by the design

**Error Log:**

_vivado.log_
```
Phase 1.2 IO Placement/ Clock Placement/ Build Placer Device
ERROR: [Place 30-640] Place Check : This design requires more Register as Flip Flop cells than are available in the target device. This design requires 89378 of such cell types but only 41600 compatible sites are available in the target device. Please analyze your synthesis results and constraints to ensure the design is mapped to Xilinx primitives as expected. If so, please consider targeting a larger device.
```

**Cell Requirement**
```
Report Instance Areas: 
+------+-------------------------------------------------------------------------+---------------------------------------------------+-------+
|      |Instance                                                                 |Module                                             |Cells  |
+------+-------------------------------------------------------------------------+---------------------------------------------------+-------+
|12    |  chiptop                                                                |ChipTop                                            | 603488|
+------+-------------------------------------------------------------------------+---------------------------------------------------+-------+
```

------------------------
**Issues faced:**
_ISSUE#01_
```bash
error: [synth 8-2715] syntax error near "dpi-c
```
Solution
1. GoTo fpga/generated-src/chipyard.fpga.arty.ArtyFPGATestHarness.GemminiCustomConfig
2. Empty SimDRAM.v (open, ctrl + a, del)
3. Open chipyard.fpga.arty.ArtyFPGATestHarness.GemminiCustomConfig.harness.v
4. del the part containing SimDRAM module instance
5. then run `make SUB_PROJECT=arty CONFIG=GemminiCustomConfig bitstream` again.