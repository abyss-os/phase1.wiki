# Platform status
Platforms are grouped in tiers:
* **Tier 1**: fully supported and all packages are available (no exceptions) - has fast, reliable builders available
* **Tier 2**: mostly supported, some exceptions may be allowed for missing packages - has intermittent or personal builders
* **Tier 3**: you're on your own, best effort attempt at making it bootable but it will require some work - no builders

| Arch      | Endian | Tier | RELRO              | PIE                | LLVM | LLD                | Self Hosting       | Kernel             | Bootloader         |
|-----------|--------|------|--------------------|--------------------|------|--------------------|--------------------|--------------------|--------------------|
| x86_64    | Little | 1    | :heavy_check_mark: | :heavy_check_mark: | 10   | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| aarch64   | Little | 1    | :heavy_check_mark: | :heavy_check_mark: | 10   | :heavy_check_mark: | :heavy_check_mark: | :x:                | :heavy_check_mark: |
| mips64    | Big    | 2    | :heavy_check_mark: | :heavy_check_mark: | 10   | :x:                | :heavy_check_mark: | :heavy_check_mark: | N/A                |
| mips64el* | Little | 3    | :x:                | :x:                | 10   | :x:                | :x:                | :x:                | N/A                |
| riscv64*  | Little | 3    | :heavy_check_mark: | :heavy_check_mark: | 10   | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                |
| ppc64le   | Little | 3    | :x:                | :x:                | 10   | :x:                | :x:                | :x:                | :x:                |

* [**mips64el**] WIP, qemu emul
* [**riscv64**] Clang currently crashes building musl, so although everything else is llvm built, musl remains built by gcc, qemu emul
* [**ppc64le**] Not currently being worked on

For those platforms missing builders, packages are not built and will likely require significant work to bring them back to a working state.
Also see: [builders](builders)
