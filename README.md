# MOSTECUM6507SBC
This is the implimentation of 6507 CPU SBC 

##SYSTEM MEMORY PROFILE 

0x0 - 0x0FFF   

System LOW RAM

(4KB)

0x1000-0x13FF

System Video buffer, 320*240 pixel related + 128 Byte buffer 

(1KB)

0x1400-0x17FF

I/O + potential high memory paging system switching

(1KB) 

0x1800 - 0x1FFF

System ROM

(2KB)

#system chips select: 

UM6507 from atiari 2600 
SRAM： 
CY7C168A-25PC X2  
(4KB)
CY7C148-35PC X2 
(1KB)

ROM 
28C16
2KB ROM 

[ ] MOS 6507

1


[ ] AS6C6264 8K×8 SRAM

1


[ ] 6116 2K×8 SRAM

1


[ ] AT28C16 2K×8 EEPROM

1


[ ] 74HCT138

1


[ ] 74HCT08

1


[ ] 74HCT14

1


[ ] 1MHz 5V Oscillator

1


[ ] 74HCT74（可选）

1


[ ] 10kΩ 电阻

3


[ ] 1kΩ 电阻

1


[ ] 100nF 电容

每颗 IC 一个


[ ] 10–47µF 电容

2–3


[ ] Reset Button

1


[ ] LED + 5V Power Supply

各 1


[ ] DIP Sockets

按芯片封装配置


[ ] Expansion / Debug Header

若干
