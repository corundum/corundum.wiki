This is a summary of the various devices supported by Corundum, including support for various ancillary features.  

| Manufacturer | Board        | FPGA     | PCIe IF   | Network IF | I2C (1) | MAC (2) | FW update |
|--------------|--------------|----------|-----------|------------|---------|---------|-----------|
| Alpha Data   | ADM-PCIE-9V3 | XCVU3P   | Gen 3 x16 | 2x QSFP28  | N (3)   | Y (5)   | Y         |
| Exablaze     | ExaNIC X10   | XCKU035  | Gen 3 x8  | 2x SFP+    | N (3)   | Y       | Y         |
| Exablaze     | ExaNIC X25   | XCKU3P   | Gen 3 x8  | 2x SFP28   | N (3)   | Y       | Y         |
| Silicom      | fb2CG@KU15P  | XCKU15P  | Gen 3 x16 | 2x QSFP28  | Y       | N (6)   | Y         |
| Digilent     | NetFPGA SUME | XC7V690T | Gen 3 x8  | 4x SFP+    | Y       | N (7)   | N (8)     |
| Xilinx       | Alveo U50    | XCU50    | Gen 3 x16 | 1x QSFP28  | N (4)   | Y       | Y         |
| Xilinx       | Alveo U200   | XCU200   | Gen 3 x16 | 2x QSFP28  | Y       | Y       | Y         |
| Xilinx       | Alveo U250   | XCU250   | Gen 3 x16 | 2x QSFP28  | Y       | Y       | Y         |
| Xilinx       | Alveo U280   | XCU280   | Gen 3 x16 | 2x QSFP28  | N (4)   | Y       | Y         |
| Xilinx       | VCU108       | XCVU095  | Gen 3 x8  | 1x QSFP28  | Y       | Y (5)   | Y         |
| Xilinx       | VCU118       | XCVU9P   | Gen 3 x16 | 2x QSFP28  | Y       | Y (5)   | Y         |
| Xilinx       | VCU1525      | XCVU9P   | Gen 3 x16 | 2x QSFP28  | Y       | Y (5)   | Y         |
| Xilinx       | ZCU106       | XCZU7EV  | Gen 3 x4  | 2x SFP+    | Y       | Y (5)   | Y         |

Notes:
1. I2C access to optical modules
2. Persistent MAC address storage
3. Supported in hardware, driver support in progress
4. Limited read/write access via BMC pending driver support, full read/write access requires support in BMC firmware
5. Can read MAC from I2C EEPROM, but EEPROM is blank from factory
6. MAC available from BMC, but accessing BMC is not yet implemented
7. No on-board EEPROM
8. Flash sits behind CPLD, not currently exposed via PCIe

This table contains a summary of the design variants in the repository and some of the important parameters.  

| Board        | Design     | Config | RXQ | TXQ | MTU | MAC  | PTP   |
|--------------|------------|--------|-----|-----|-----|------|-------|
| ADM-PCIE-9V3 | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| ADM-PCIE-9V3 | mqnic      | 2x1    | 256 |  8K |  2K |  25G | N (1) |
| ADM-PCIE-9V3 | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| ADM-PCIE-9V3 | mqnic_tdma | 2x1    | 256 | 256 |  2K |  10G | Y     |
| ExaNIC X10   | mqnic      | 2x1    | 256 |  1K |  2K |  10G | Y     |
| ExaNIC X10   | mqnic_tdma | 2x1    | 256 | 256 |  2K |  10G | Y     |
| ExaNIC X25   | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| fb2CG@KU15P  | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| fb2CG@KU15P  | mqnic      | 2x1    | 256 |  8K |  2K |  25G | N (1) |
| fb2CG@KU15P  | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| NetFPGA SUME | mqnic      | 2x1    | 256 | 512 |  2K |  10G | Y     |
| Alveo U50    | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| Alveo U50    | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| Alveo U200   | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| Alveo U200   | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| Alveo U250   | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| Alveo U250   | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| Alveo U280   | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| Alveo U280   | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| VCU108       | mqnic      | 1x1    | 256 |  2K |  2K |  10G | Y     |
| VCU108       | mqnic_tdma | 1x1    | 256 | 256 |  2K |  10G | Y     |
| VCU118       | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| VCU118       | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| VCU118       | mqnic_tdma | 2x1    | 256 | 256 |  2K |  10G | Y     |
| VCU1525      | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |
| VCU1525      | mqnic      | 2x1    | 256 |  8K | 16K | 100G | N (1) |
| ZCU106       | mqnic      | 2x1    | 256 |  8K |  2K |  10G | Y     |

Notes:
1. PTP CDC module does not currently close timing at required clock frequency

