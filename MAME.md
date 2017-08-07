# Steps to build from source on Ubuntu

```
git clone git@github.com:mamedev/mame.git
cd mame
make REGENIE=1 TOOLS=1 -j5
```
The REGENIE option is kind of like "make clean" it make sure all the object files are regenerated.

The "TOOLS" option makes sure all the tools like "imgtool" are built.

The "mame64" executable and all the tools are built in the source directory.  I add this directory to my path in my .bashrc file.

# Installing ROMs

I created a new directory mame/roms and placed the roms in there.

# Resources

[MAME compile](http://docs.mamedev.org/initialsetup/compilingmame.html) Instructions for compiling MAME from source.

[archive.org](https://archive.org/details/MAME_0.185_ROMS_bios-devices) Has repositories of MAME roms.

[imgtool doc](http://docs.mamedev.org/tools/imgtool.html) imgtool is part of the mame distribution.  It is used to create coco2 disk images.

[MAME command line options](http://easyemu.mameworld.info/mameguide/mameguide-options.html)

