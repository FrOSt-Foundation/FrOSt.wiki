Block 0:
========

* Words 0, 1: filesystem identifier `0xFF16, 0xFF16`. Identifies the disk as FFAT-16 compatible.
* Words 2, 3: Disk serial number. Default issued by the `format` command is is 0xF057, 0x1337.
* 15 following words: Human-readable disk name. Fill with 0's if needed.

Block 1:
========
* The FAT occupies block 1. There are as many entries as files. They can be in the wrong order but there may not be blank between entries.

Structure of the FAT:
---------------------
An entry is 16 words long.

* Word 0: File size in sectors.
* Word 1: Beginning sector.
* 14 following words: File name.

Because of the data it's supposed to hold, an entry can't have any 0's in it. When such an occurence is found, it's considered the end of the FAT.

A file is simply a suite of one or more sectors. No flags, no extensions. It's the user's job to determine what type of files he's working with.

When the FAT de-references a sector, the data stays on the disk but may be overwritten. It's the user's job to overwrite sensitive data before deleting the file.