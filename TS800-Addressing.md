

|Device Name|            System | SubSytem   | SubSubSystem | Channel |
|All bits |     0xff |     ff     |    ff          |   ff |
 
|Ion Chamber |  0x58 |     00     |    00          |   00-15

CRDC |   0x58 |     01     |    00 (CRDC 1) |   00-223 
                                01 (CRDC 2) |   00-223

Scint|        0x58 |     02     |    00 (E1)         |   00
              0x58 |     02     |    01 (E2)         |   00
              0x58 |     02     |    02 (E3)         |   00

TOF|          0x58 |     03     |    00 (OBJ TDC)     |   00
              0x58 |     03     |    01 (XFP TDC)     |   00
              0x58 |     03     |    02 (OBJ TAC)     |   00
              0x58 |     03     |    03 (XFP TAC)     |   00
              0x58 |     03     |    04 (RF)          |   00
              0x58 |     03     |    05 (SI)          |   00

MTOF|         0x58 |     04     |    00          |   00

Hodo|         0x58 |     05     |    00          |   00