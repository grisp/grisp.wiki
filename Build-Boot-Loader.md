Building your own bootloader in general is not necessary. But if you need to do it anyways here is how:

The bootloader uses its version string from git using `git describe --abbrev=4 --dirty --always --tags`.

For the releases we use the following steps:

- Create a tag like "bootloader-V1.0.2".
- Check out that tag in a fresh copy of the repo.
- Build the tools and libraries.
- Go to grisp-bootloader and execute "make".
- Move the new executable from `b_atsamv/bootloader.exe` to `binaries/bootloader.exe`
- Strip symbols using `../rtems-install/rtems-4.12/bin/arm-rtems4.12-strip binaries/bootloader.exe`

- Check in new executable after testing.