# DeepILA

**A DDR-backed logic analyzer for AMD/Xilinx adaptive SoCs.**

> [!IMPORTANT]
> **This repository (DeepILA_draft) contains no source code.** It is a
> summary of the project described in the paper *DeepILA: A DDR-Backed Logic
> Analyzer for AMD/Xilinx Adaptive SoCs*.
>
> **Reviewers of the paper:** to obtain the source code, please request it by
> e-mail at the contact addresses listed at the end of this page.

## What it does

On-chip logic analyzers such as the AMD/Xilinx ILA store their samples in
BRAM and are read out over JTAG with Vivado. This limits capture depth to at
most 131,072 samples and ties every debug session to a JTAG link and a
vendor tool.

DeepILA is a capture core for AMD/Xilinx SoCs that streams every sample of
its probe vector (64 bits by default) into the DDR memory of the processing
system. Capture depth is set by how much DDR is reserved, not by BRAM.
Arming, trigger configuration and readout all run from embedded Linux, with
no JTAG and no vendor tool during normal operation.

## How it works

- **Trigger and capture.** The probe signals are evaluated every cycle by a
  per-bit trigger unit: each bit can match a level or an edge and join an AND
  group or an OR group. A capture state machine keeps a configurable number of
  samples before the trigger and packs each cycle into a 128-bit word with
  the probe data, a 32-bit timestamp and markers for the trigger sample, the
  first sample after arming and the last sample of the capture.
- **Path to DDR.** The words cross into the stream clock domain through a
  Gray-coded asynchronous FIFO. An AXI4-Stream master feeds them to a
  Scatter-Gather AXI DMA, which writes a circular capture ring in a reserved
  region of DDR.
- **Clock domains.** The core has three independent clock domains (probe,
  control and stream), crossed with the asynchronous FIFO and with 2-FF and
  toggle synchronizers.
- **Control from Linux.** An AXI4-Lite register bank exposes control and
  status. A kernel driver presents each core as a character device with
  ioctl, zero-copy `mmap` and `poll`, and supports several instances. A
  command-line tool arms the core, sets the triggers and dumps the ring to a
  file. A Python script converts the dump to CSV or to VCD for GTKWave,
  restores the chronological order and reports any lost samples.

## Key results

Measured on a ZCU104 board (Zynq UltraScale+ MPSoC), as reported in the
paper:

- 8.4 M samples (128 MiB ring) captured at 244.8 MHz without loss, with the
  DMA stream clock at 250 MHz: 64 times the maximum depth of the on-chip ILA.
- The core uses 732 LUTs, 1,172 flip-flops and 2 BRAM tiles, whatever the
  capture depth.
- The stream clock must run slightly faster than the probe clock; a margin
  of at least 1 % removes all losses.

## Project contents

The full project, available to reviewers on request, includes the VHDL
capture core, a self-checking VHDL-2008 testbench, a Vivado script that
rebuilds the ZCU104 reference design, the Linux kernel driver, the
command-line tool, the dump converter, the device-tree fragment and an
integration guide. It was developed with AMD Vivado 2026.1 and PetaLinux
2026.1 (Linux 6.18).

## Citing

```bibtex
@inproceedings{rubino2027deepila,
  author    = {Rubiño, Renzo and Sutter, Gustavo},
  title     = {{DeepILA}: A {DDR}-Backed Logic Analyzer for {AMD/Xilinx} Adaptive {SoCs}},
  booktitle = {to be define},
  year      = {to be define}
}
```

## Acknowledgments

This work has been partially supported by the Madrid Regional Government
(Comunidad de Madrid) through the Industrial Doctorates grant program
(Ref. IND2025/TIC-36481).

## Contact

To request the source code, write to:

- Renzo Rubiño: renzo.rubinno@estudiante.uam.es
- Gustavo Sutter: gustavo.sutter@uam.es

High Performance Computing and Networking group, Escuela Politécnica
Superior, Universidad Autónoma de Madrid.
