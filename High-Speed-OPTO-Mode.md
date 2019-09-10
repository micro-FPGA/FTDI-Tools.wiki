FTDI FT2232H channel B can be used in special mode "high speed opto" - this mode is not limited to opto-isolation use cases. The benefit of opto mode is increased interface speed and fully transparent operation on the host (no change of application code needed).

# Requirements
Supported FTDI devices
* FT2232D
* FT2232H


# Compatible Hardware
|Product|FTDI Device|Modes|Default Mode|FPGA Type|
|-------|-----------|-----|------------|---------|
|[AnalogMAX](https://wiki.trenz-electronic.de/display/PD/TEI0010+-+AnalogMax)|FT2232H|UART/OPTO|UART|10M08|
|[AnalogMAX DAQ1](https://wiki.trenz-electronic.de/display/PD/TEI0015+-+AnalogMAX+DAQ1)|FT2232H|UART/OPTO/AFIFO|AFIFO 245|10M08|
|[AnalogMAX DAQ2](https://wiki.trenz-electronic.de/display/PD/TEI0016+-+AnalogMAX+DAQ2)|FT2232H|UART/OPTO/AFIFO|AFIFO 245|10M08|
|[LXO2000](https://wiki.trenz-electronic.de/display/PD/TEL0001+-+LXO2000)|FT2232H|UART/OPTO|UART|XO2-4000|
|[MAX1000](https://wiki.trenz-electronic.de/display/PD/TEI0001+-+MAX1000)|FT2232H|UART/OPTO|UART|10M08|

# Known products using opto-mode
AnalogMAX DAQ1 and DAQ2 in REV 1 did use opto-isolate mode. LXO2000 was used in opto mode for early DSD Audio experiments. 

# IP Cores
TBD

# Host Application
FTDI devices in opto mode will be visible as normal UART devices on the host and no special drivers or settings (as long as EEPROM is configured) are needed, also UART settings on the host are not used, there is no difference what baud-rate is selected the interface works at maximum speed anyway.

# FTDI EEPROM settings
High speed opto mode requires one simple setting to be done in the FTDI EEPROM to enable the opto-mode, this can be done with the FTDI tool FT_PROG.

WARNING: FT_PROG will automatically ERASE the user EEPROM content at any write the EEPROM without any warnings. If the user EEPROM contains important information like Xilinx tools license, then this information would be erased and the USB adapter may be unusable.

FT_PROG is provided by FTDI [FT_PROG Download](https://www.ftdichip.com/Support/Utilities.htm#FT_PROG) there is also a red warning on the download page about the "user EEPROM" issue.

FTDI Appnote [AN-131](https://www.ftdichip.com/Support/Documents/AppNotes/AN_131_FT2232D_H_Fast%20Opto-Isolated%20Serial%20Interface%20mode.pdf) provides info about changing the EEPROM settings.

 