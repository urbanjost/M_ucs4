# M_ucs4

## A WIP (Work In Progress)

## Purpose

Fortran 2003 (optionally) supports internal representation of Unicode
using 4-byte-per-character UCS-4 encoding for characters/glyphs quite
well, including an option to automatically encode and decode data read
and written to UTF-8 files.

But there currently is a dearth of documentation about using Unicode from
Fortran, so a [tutorial](https://fortranwiki.org/fortran/show/Unicode)
was produced and placed in the [Fortran
Wiki](https://fortranwiki.org/fortran/show/HomePage).

As the tutorial explains you cannot forget about ASCII just yet, however.

Fortran still needs but lacks intrinsic procedures or simple methods for
converting between UCS-4 and ASCII bytes representing utf-8 encoded data.

This is the accompanying code for the Tutorial that provides that
functionality when using CHARACTER(KIND=ISO_10646) from Fortran.

### M_ucs4 module
```fortran
Use M_ucs4, only : &
 & utf8_to_ucs4, ucs4_to_utf8                      &
 & utf8_to_ucs4_via_io, ucs4_to_utf8_via_io        &
 & utf8_to_codepoints, codepoints_to_utf8          &
 & ascii_to_ucs4, ucs4_to_ascii                    &
 & extended_ascii_to_ucs4, ucs4_to_extended_ascii
```
These procedures are also useful when using source codes containing
UTF-8 encoded strings on systems where that is supported.

A companion repository detailing how to use Unicode from
Fortran when ISO_10646 support is __not__ supported is at
[M_unicode](https://github.com/urbanjost/M_unicode)

The intent is for the information to be useful for all Fortran processors,
but currently it is tested from gfortran on Linux and Cygwin.

-------------------------------------------------------------
