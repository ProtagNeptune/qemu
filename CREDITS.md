# Windows Venus display changes

This experimental branch adapts work by [rennerdo30](https://github.com/rennerdo30) from [WINQ-EMU QEMU](https://github.com/rennerdo30/winq-emu-qemu). The original licence and copyright notices remain in the source files. QEMU uses the [GNU GPL version 2](COPYING) with the individual file terms. The Vulkan readback files specify GPL-2.0-or-later.

- The [initial frame copy](https://github.com/rennerdo30/winq-emu-qemu/commit/569d58d25bcbe2d6e77e56a81d6aef9994ee6ec1) and [Vulkan replacement](https://github.com/rennerdo30/winq-emu-qemu/commit/c099b08c198d3152c39d11a6e645cb9c5dbae174) provide the Windows display surface and readback.
- The [D-Bus protocol](https://github.com/rennerdo30/winq-emu-qemu/commit/b52c7f053f26394d66483a476c5285833134a49f) and [image metadata](https://github.com/rennerdo30/winq-emu-qemu/commit/de97bfcd718c160f39f557ac62afcd1d96b042e0) let compatible Windows viewers import Vulkan memory.
- [On-demand copies](https://github.com/rennerdo30/winq-emu-qemu/commit/36999df8e7e4621097fde5bdf23476e72c0926f1) support screenshots during direct display.

- The [WHPX fault and vector handling](https://github.com/rennerdo30/winq-emu-qemu/commit/a976124f) completes accesses to unmapped guest memory and returns other general protection faults to the guest. The [unaligned section change](https://github.com/rennerdo30/winq-emu-qemu/commit/5acb9785) keeps an unaligned blob mapping from ending the emulator.

The build compiles [WINQ-EMU virglrenderer](https://github.com/rennerdo30/winq-emu-virglrenderer/tree/6d4cf5a9aa825b80248c6affac53775b0f1a5945) from source under its [MIT licence](https://github.com/rennerdo30/winq-emu-virglrenderer/blob/6d4cf5a9aa825b80248c6affac53775b0f1a5945/COPYING). Any changes of ours are in [.github/windows-venus](.github/windows-venus).

The guest driver build uses [Venera](https://github.com/Aleksanaa/Venera/tree/c71bd5dab85817490aac7e2b1ff83b3b2af72beb) by [Aleksana](https://github.com/Aleksanaa) and the Venera contributors under its [MIT licence](https://github.com/Aleksanaa/Venera/blob/c71bd5dab85817490aac7e2b1ff83b3b2af72beb/LICENSE). Its kernel driver comes from the yttrium project by Ake Rehnman and from Red Hat's virtio-win drivers, under [their own terms](https://github.com/Aleksanaa/Venera/blob/c71bd5dab85817490aac7e2b1ff83b3b2af72beb/kmd/yttrium/LICENSE). Our changes are in [.github/windows-venus-driver](.github/windows-venus-driver).
