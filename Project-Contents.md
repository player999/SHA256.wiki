`./test_run_dir` -- run directory where verilog generated along with waveforms

`./src/test/scala/ChMiner/ChMinerUnitTest.scala` -- Unit tests

`./src/main/scala/ChMiner/ChMiner.scala` -- SHA256 calculator implementation

`./src/main/tcl/SHA256_calc_hw.tcl` -- QSys tcl that implements AXI4 module for Quartus Qsys utility

`./src/main/tcl/SHA256_av_calc_hw.tcl` -- Avalon tcl that implements functionally identical Avalon module for Quartus Qsys Utility

`./Quartus_SHA256_Avalon` -- Quarus II project dir for Cyclone V target

`./Quartus_SHA256_Avalon/bootloader_commands.txt` -- sequence of bootloader commands to validate SHA256 calculator. The application is not yet ready.

`./Quartus_SHA256_Avalon/SHA256.qpf` -- Project file

`./Quartus_SHA256_Avalon/soc_system.qsys` -- Qsys SoC design file

`./Quartus_SHA256_Avalon/SHA256_SOC.v` -- Toplevel design file

`./Quartus_SHA256_Avalon/Sha256Avalon.v` -- Avalon module for SHA256 calculation

