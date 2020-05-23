# Platform status
Platforms are grouped in tiers:
* **Tier 1**: fully supported and all packages are available (no exceptions) - has fast, reliable builders available
* **Tier 2**: mostly supported, some exceptions may be allowed for missing packages - has intermittent or personal builders
* **Tier 3**: you're on your own, best effort attempt at making it bootable but it will require some work - no builders

| Arch        | Tier | RELRO              | PIE                | LLVM | LLD                | Self Hosting       | Kernel*            | Bootloader         |
|-------------|------|--------------------|--------------------|------|--------------------|--------------------|--------------------|--------------------|
| x86_64      | 1    | :heavy_check_mark: | :heavy_check_mark: | 10   | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| aarch64     | 1    | :heavy_check_mark: | :heavy_check_mark: | 10   | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| mips64      | 2    | :heavy_check_mark: | :heavy_check_mark: | 10   | :x:                | :heavy_check_mark: | :heavy_check_mark: | N/A                |
| mips64el    | 3    | :heavy_check_mark: | :heavy_check_mark: | 10   | :x:                | :heavy_check_mark: | :x:                | N/A                |
| riscv64     | 3    | :heavy_check_mark: | :heavy_check_mark: | 10   | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                |
| powerpc64le | 3    | :heavy_check_mark: | :heavy_check_mark: | 10   | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                |
| s390x       | 3    | :x:                | :x:                | n/a  | :x:                | :x:                | :x:                | :X:                |

* [**mips64el**] WIP, qemu emul
* [**riscv64**][**powerpc64le**] Clang currently crashes building musl, so although everything else is llvm built, musl remains built by gcc
* [**s390x**] E_NOTIME

* *Kernel* means one is buildable, not that it is bootable on real hardware.

For those platforms missing builders, packages are not built and will likely require significant work to bring them back to a working state.
Also see: [builders](builders)
