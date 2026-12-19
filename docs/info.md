## How it works

This project wraps the supplied three-voice audio synthesizer in the Tiny Tapeout SKY130 interface. The wrapper accepts serial register writes and presents the signed 16-bit audio sample on the 16 output pins.

### Serial register write

Hold `ui_in[2]` low, then clock exactly 35 bits MSB-first on `ui_in[1]`: the 3-bit register address followed by 32-bit write data. `ui_in[0]` carries the data. Raise chip select to commit the write.

### Audio output

`uo_out[7:0]` carries sample bits 7:0. `uio_out[7:0]` carries sample bits 15:8; all bidirectional pins are configured as outputs.

### External hardware

A clock source and reset signal are required. Connect the 16 output pins to a suitable digital audio interface or external DAC.
