# Both sides of the register

I'm Alessandro, an embedded computer engineer. Above the register I write firmware and the tools that generate it. Below it I design the logic. Some projects go all the way across. Off the clock I build trading strategies that (mostly) work.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/register-dark.svg">
  <img src="assets/register-light.svg" width="880" alt="A 32-bit register: bits 31 to 16 are Above the Register (software), bits 15 to 0 are Below the Register (silicon)">
</picture>

## Above the Register

Three small Python generators for the C I got tired of writing by hand. More in [the software lab](https://www.alessandrosalvato.com/above-the-register).

| [fsmforge](https://github.com/sandrosalvato94/fsmforge) | [pycframe](https://github.com/sandrosalvato94/pycframe) | [rtosmsg](https://github.com/sandrosalvato94/rtosmsg) |
|---|---|---|
| C code generator for finite state machines. | C99 data types from a Python description of serial protocol messages. | C code generator for messages sent through FreeRTOS queues. |

## Below the Register

More in [the silicon lab](https://www.alessandrosalvato.com/below-the-register).

- [ElectronicsForEmbeddedSystems](https://github.com/sandrosalvato94/ElectronicsForEmbeddedSystems) (archived): a camera built from an STM32, an FPGA and a breadboard. OV7670 over DCMI, a UART made of gates, an SDRAM controller, a buck converter for the flash.

## Across the Register

The projects that go from C down to the gates. More on [the projects page](https://www.alessandrosalvato.com/across-the-register).

- [RISCV-VHDL](https://github.com/sandrosalvato94/RISCV-VHDL) (in progress): an RV32IM core with a five-stage pipeline, VHDL-2008, simulated with GHDL. Aiming at an open-source ASIC flow.
- [MyDLX](https://github.com/sandrosalvato94/MyDLX) (archived): a five-stage pipelined DLX in VHDL, with forwarding and a branch predictor. You can [run it in your browser](https://www.alessandrosalvato.com/mydlx-emulator).

## Latest from the blog

<!-- BLOG-POST-LIST:START -->
- 05 Dec 2026 · [How to Use the MyDLX Pipeline Emulator](https://www.alessandrosalvato.com/post/mydlx-pipeline-emulator-user-manual)
- 03 Dec 2026 · [I Tried Rotating 19 Trading Systems. Doing Nothing Won.](https://www.alessandrosalvato.com/post/rotating-trading-systems-simulation)
- 26 Nov 2026 · [C in 2026: The Mistakes I Still See in Firmware Code Reviews](https://www.alessandrosalvato.com/post/c-in-2026-the-mistakes-i-still-see-in-firmware-code-reviews)
<!-- BLOG-POST-LIST:END -->

More at [alessandrosalvato.com/blog](https://www.alessandrosalvato.com/blog).
