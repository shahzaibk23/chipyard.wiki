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