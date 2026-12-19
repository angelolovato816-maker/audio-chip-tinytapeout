# OVR Audio Chip — Tiny Tapeout SKY130

A Tiny Tapeout SKY130 project built from the supplied Verilog audio synthesizer.

- RTL top: `tt_um_audio_chip`
- Register programming: 35-bit serial write interface
- Audio output: signed 16-bit sample on `uo_out[7:0]` and `uio_out[7:0]`
- PDK flow: SKY130A using the official Tiny Tapeout GDS action

See [docs/info.md](docs/info.md) for the interface details. The original simulation testbench is retained in `test/tb_all.v`.
