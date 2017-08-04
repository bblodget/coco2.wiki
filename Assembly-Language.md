# Running an assembly language program on coco2 under MAME

Given an assembly langue program called "bubble_sort.asm" you can compile it into a binary called "sort.bin" with the lwtools

`lwasm bubble_sort.asm --6809 --list --symbols --6800compat --output=sort.bin --format=decb`

You can create a new coco2 disk using the imgtool command that is part of MAME.

`imgtool create coco_jvc_rsdos 180K-RS.DSK`

Next you can write "sort.bin" to the newly created disk.

`imgtool put coco_jvc_rsdos 180K-RS.DSK sort.bin sort.bin`

Finally you can run coco2 with access to the new disk under MAME:

`mame64 coco2 -skip_gameinfo -window -flop1 ~/projects/coco2/asm/bubble_sort/180K-RS.DSK`

Once the coco2 boots under MAME, you can get a list of the contents of the disk.

`DIR`

Now load "SORT.BIN" to address location $4000

`LOADM "SORT.BIN",4000`

The SORT.BIN program sorts the characters that are on the display.  To limit the number of characters that are sorted type:

`CLS`

Now to run the SORT.BIN program type:

`EXEC 4000`

So the characters it is going to sort are

```
OK
EXEC 4000
```

The output after running SORT.BIN is

```
CEEKOX
0004
```

# Resources

Here is a list of resources for Assembly Language programming for the coco2.

[6809 Assembly Language Programming on the Color Computer Using MAME!](https://www.youtube.com/watch?v=DpCoNyW2MfA) This Youtube video gives a good overview on how to use the MAME debugger on your 6809 assembly language programs compiled with the lwtools.

[TRS-80 Color Computer Assembly Language Programming](http://os9projects.com/CD_Archive/TUTORIAL/COCO/COCOASSEMBLY/CoCoAssemblyLang_Color.pdf)  This book has a copyright of 1983 and was published by Radio Shack. It covers assembly language programming on the coco using the EDTASM+ program.

[LWTOOLS](http://lwtools.projects.l-w.ca/) The main website for the LWTOOLS.

[LWTOOLS manual](http://lwtools.projects.l-w.ca/manual/manual.html) A HTML version of the LWTOOLS manual.

[imgtool doc](http://docs.mamedev.org/tools/imgtool.html) imgtool is part of the mame distribution.  It is used to create coco2 disk images.

[Disk Basic Commands](http://www.cs.unc.edu/~yakowenk/coco/text/diskbasic.html) Used to load a program into memory from disk.  

