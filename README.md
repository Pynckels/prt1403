# prt1403

Print a text file to PDF in IBM 1403 retro style

![Fortran source code example](tests/testOut/test2.png)

---

## Examples

Examples of what can be done with prt1403 can be found at https://github.com/Pynckels/prt1403/tree/main/tests/testOut

The commands to create the examples can be found at https://github.com/Pynckels/prt1403/blob/main/tests/runtests.sh

### Using prt1403 with DosBox-X

For instructions on configuring DosBox-X to use prt1403, please refer to the following video: [![Retro printing with DosBox-x](https://img.youtube.com/vi/yY5HkZ3TIJM/0.jpg)](https://youtu.be/yY5HkZ3TIJM)

### Using prt1403 with Geany

To configure Geany:

- In the menu, go to `Edit -> Preferences -> Printing`
- Select `Use an external command for printing`
- Set the command to: `$HOME/.local/bin/prt1403 -e -y -u GEANY -j %e -o "%p/%e.pdf" "%p/%f"`

### Using prt1403 with SDL Hercules Hyperion (in SOCKDEV mode)

This part of the documentation is a work in progress.

### Using prt1403 with SDL Hercules Hyperion (in PIPELINE mode)

prt1403 can be used with [SDL Hercules Hyperion](https://github.com/SDL-Hercules-390/hyperion) to turn the output of an emulated 1403 printer into PDF files. Hercules pipes everything printed on a device to the helper program `hercules_prt1403_pipe`, which saves it as a `.spool` file in a host directory. When the printer is re-initialized with `devinit`, the spooled file is converted to a `.pdf` file with `prt1403`.

1. **Setup - step 1 - Install the helper program.** Copy `hercules_1403_pipe` to a directory in your `PATH`. The Linux install below shows exactly this.

2. **Setup - step 2 - Configure the printers** in your Hercules `.conf` file. Anything printed on these devices is piped to `hercules_1403_pipe`, which writes to the given directory. Giving each printer its own directory prevents race conditions in the conversion program. The number of defined 1403 printers is not limited to two.

    ```
    # Printers      anything you print will be piped to a directory
    #               Giving each printer its own directory can prevent
    #               racing conditions in the conversion program
    000E    1403    "| hercules_1403_pipe 00E ./prt/prt_00E"
    000F    1403    "| hercules_1403_pipe 00F ./prt/prt_00F"
    ```

3. **At boot** the hercules hardware console shows

    ```
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CREATING LOCAL SPOOL DIRECTORY ./prt/prt_00E
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00E
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00E READY
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00E
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00E READY
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00E/261119-162457-86b3.spool
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00E/261119-162457-86b3.spool READY
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: RECEIVING DATA FROM STDIN INTO ./prt/prt_00E/261119-162457-86b3.spool
  
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CREATING LOCAL SPOOL DIRECTORY ./prt/prt_00F
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00F
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00F READY
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00F
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00F READY
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00F/261119-162457-6079.spool
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00F/261119-162457-6079.spool READY
    16:24:57 [MSG] HERCULES PRINTER SYSTEM: RECEIVING DATA FROM STDIN INTO ./prt/prt_00F/261119-162457-6079.spool
    ```

4. **Start the printers** on the Hercules hardware console, each with its own spool class:

    ```
    /START 00E CLASS E
    /START 00F CLASS F
    ```

   Check that they are running with:

    ```
    /QUERY UR
        16:25:33 PRT  00E STARTED   SYSTEM   CLASS = E   SEP
        16:25:33 PRT  00F STARTED   SYSTEM   CLASS = F   SEP
    ```

5. **Printing** from a CMS user:

    Select the spool class of the printer you want to use and print a file:

    ```
    spool prt class e
    print profile exec a
    spool prt class f
    print hello c a
    ```

    On the Hercules console you will see the spool output and the pipe receivers starting:

    ```
    16:31:52 PRT  00E OUTPUT OF CMSUSER  FILE  = 0054 RECDS= 000014 COPY= 01  E PRT
    16:32:01 PRT  00F OUTPUT OF CMSUSER  FILE  = 0055 RECDS= 000005 COPY= 01  F PRT
    ```

    On the host, each printed file is stored as a `.spool` file named after the device and a timestamp (`yymmdd-hhmmss-random`):

    ```
    prt/prt_00F:
    -rw-rw-r-- 1 acid acid 12778 Nov 19 16:32 261119-162457-6079.spool

    prt/prt_00E:
    -rw-rw-r-- 1 acid acid 12966 Nov 19 16:31 261119-162457-86b3.spool
    ```

6. **Convertion to PDF** starts when the printer is re-initialized with `devinit` on the Hercules console or when the running mainframe OS is shut down and Hercules exited. This closes the pipe, after which prt1403 converts the spooled listing:

    ```
    devinit 00E

    HHC01114I 0:000E Printer: sending pipe receiver with pid 29698 signal 15
    HHC01107I 0:000E Printer: pipe receiver with pid 29698 terminating
    HHC01106I 0:000E Printer: pipe receiver with pid 32034 starting
    HHC02245I 0:000E device initialized
    16:36:18 [MSG] HERCULES PRINTER SYSTEM: CREATING LOCAL SPOOL DIRECTORY ./prt/prt_00E
    16:36:18 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00E
    16:36:18 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00E READY
    16:36:18 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00E
    16:36:18 [MSG] HERCULES PRINTER SYSTEM: CREATING LISTING FILE ./prt/prt_00E/261119-162457-86b3.lst
    16:36:18 [MSG] HERCULES PRINTER SYSTEM: CREATING LISTING FILE ./prt/prt_00E/261119-162457-86b3.lst READY
    16:36:18 [MSG] HERCULES PRINTER SYSTEM: CREATING PDF FILE ./prt/prt_00E/261119-162457-86b3.pdf
    16:36:19 [MSG] HERCULES PRINTER SYSTEM: CREATING PDF FILE ./prt/prt_00E/261119-162457-86b3.pdf READY
    16:36:19 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00E READY
    16:36:19 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00E/261119-163618-d01d.spool
    16:36:19 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00E/261119-163618-d01d.spool READY
    16:36:19 [MSG] HERCULES PRINTER SYSTEM: RECEIVING DATA FROM STDIN INTO ./prt/prt_00E/261119-163618-d01d.spool

    devinit 00F

    HHC01114I 0:000F Printer: sending pipe receiver with pid 29700 signal 15
    HHC01107I 0:000F Printer: pipe receiver with pid 29700 terminating
    HHC01106I 0:000F Printer: pipe receiver with pid 32052 starting
    HHC02245I 0:000F device initialized
    16:36:28 [MSG] HERCULES PRINTER SYSTEM: CREATING LOCAL SPOOL DIRECTORY ./prt/prt_00F
    16:36:28 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00F
    16:36:28 [MSG] HERCULES PRINTER SYSTEM: REMOVING STALE TEMPORARY FILES IN ./prt/prt_00F READY
    16:36:28 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00F
    16:36:28 [MSG] HERCULES PRINTER SYSTEM: CREATING LISTING FILE ./prt/prt_00F/261119-162457-6079.lst
    16:36:28 [MSG] HERCULES PRINTER SYSTEM: CREATING LISTING FILE ./prt/prt_00F/261119-162457-6079.lst READY
    16:36:28 [MSG] HERCULES PRINTER SYSTEM: CREATING PDF FILE ./prt/prt_00F/261119-162457-6079.pdf
    16:36:29 [MSG] HERCULES PRINTER SYSTEM: CREATING PDF FILE ./prt/prt_00F/261119-162457-6079.pdf READY
    16:36:29 [MSG] HERCULES PRINTER SYSTEM: CONVERTING TRAILING SPOOL FILES IN ./prt/prt_00F READY
    16:36:29 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00F/261119-163628-4fbd.spool
    16:36:29 [MSG] HERCULES PRINTER SYSTEM: CREATING SPOOL FILE ./prt/prt_00F/261119-163628-4fbd.spool READY
    16:36:29 [MSG] HERCULES PRINTER SYSTEM: RECEIVING DATA FROM STDIN INTO ./prt/prt_00F/261119-163628-4fbd.spool
    ```

    On the host, each converted file is stored as a `.pdf` file named after the device and a timestamp (`yymmdd-hhmmss-random`) and a new `.spool` file is opened for the printer:

    ```
    prt/prt_00F:
    -rw-rw-r-- 1 acid acid     0 Nov 19 16:36 261119-163628-4fbd.spool
    -rw-rw-r-- 1 acid acid 32572 Nov 19 16:36 261119-162457-6079.pdf

    prt/prt_00E:
    -rw-rw-r-- 1 acid acid     0 Nov 19 16:36 261119-163618-d01d.spool
    -rw-rw-r-- 1 acid acid 31661 Nov 19 16:36 261119-162457-86b3.pdf
    ```

    The resulting PDF files appear in the printer's host directory where the `.lst` files were before the conversion.

---

## Installing

### Linux

The easiest way to install prt1403 is as follows.

    mkdir -p ~/.local/bin

    git clone https://github.com/Pynckels/prt1403.git
    pip install -r ./prt1403/requirements.txt
 
    mv ./prt1403/prt1403               ~/.local/bin/prt1403
    mv ./prt1403/hercules_1403_pipe    ~/.local/bin/hercules_1403_pipe
    mv ./prt1403/hercules_1403_sockdev ~/.local/bin/hercules_1403_sockdev

    chmod +x ~/.local/bin/prt1403

    rm -r prt1403

If running the program does not function, logging out and back in can help to update your $PATH.

### Mac

Contact me and we'll cook something up together.

### Windows

This program has been tested under Windows 7. The way to install is as follows.

1. Create a folder called PRT1403
2. Download PRT1403 to this folder
3. Download to this folder a current version of Python from the following website:
    https://www.python.org/downloads/windows/
    For a Windows 7 32-bit system, this is python-3.8.7rc1.exe
4. In the PRT1403 folder, execute the pip command to download the Python requirements
    py -m pip install fonttools
    py -m pip install fpdf2
    py -m pip install pillow
5. Then test the installation by executing the PRT1403 help command.
    py PRT1403 --help    

---

## Syntax

To get the command line syntax the -h and the --help option can be used.

    prt1403 --help

This results in the following information.

    usage: prt1403 [-h] [-a] [-c {BLUE,GRAY,GREEN,WHITE}] [-d {DMY,MDY,YMD}] [-e] [-f FONT] [-i NAME] [-j jobID] [-L {6,8}] [-l] [-n]
                   [-o <Output file>] [-p POINTS] [-s {SMALL,MEDIUM,WIDE}] [-u userID] [-v] [-y]
                   <Input file>

    Print a text file to PDF in IBM 1403 retro style

    positional arguments:
      <Input file>          File to process or - for stdin.

    options:
      -h, --help            show this help message and exit
      -a, --asaCarriageControl
                            Handle first char of each line as ASA carriage control.
      -c, --color {BLUE,GRAY,GREEN,WHITE}
                            Color of form preprint. Text color is black.
      -d, --datefmt {DMY,MDY,YMD}
                            Date format on header.
      -e, --separator       Print separator page.
      -f, --font FONT       Choose between FONT1403, FONTMONO or an installed font.
      -i, --filename NAME   Override file name/path on separator page.
      -j, --jobid jobID     Job identifier (1 to 8 alphanumeric characters).
      -L, --lpi {6,8}       Lines per inch (6 = 66 lines/page, 8 = 88 lines/page).
      -l, --linenum         Print line numbers.
      -n, --noheader        Disable printing of page headers.
      -o, --outfile <Output file>
                            Output file name.
      -p, --points POINTS   Size of font in points (e.g. 10). Not used for FONT1403 or FONTMONO.
      -s, --size {SMALL,MEDIUM,WIDE}
                            Paper width 9.5", 12" or 14.5". Paper height is 11"
      -u, --userid userID   User identifier (1 to 8 alphanumeric characters).
      -v, --version         Show program version and exit.
      -y, --overwrite       Overwrite output file.

---

## Fonts

The default font is `FONTMONO` (IBMPlexMono-Regular.ttf) which comes with this program.

    prt1403 -o example.pdf example.txt

There is also the choice for `FONT1403` (IBM140310Pitch-Regular-MRW.ttf) which also comes with this program. The latter has a limited character set, but is a very good representation of the original 1403 printer chain. To use `FONT1403` you can use the option -f/--font.

    prt1403 -f FONT1403 -o example.pdf example.txt

Note that the option -p/--points is disregarded when using the fonts `FONTMONO` or `FONT1403`.

If you want to use fonts that are installed on your pc, that's also possible. To find the installed fonts on Linux, you can use the following commands:

    fc-list | grep -ioP '.*\.(otf|ttf)(?=:)'

To use an installed font and resize it you can use the option -f/--font and -p/--points to scale the font.

    prt1403 -s SMALL -f '/usr/share/fonts/truetype/Jellyka_Estrya_Handwriting/Jellyka_Estrya_Handwriting.ttf' -p 38 -o example.pdf example.txt

This looks like:

![Fortran source code example with chosen font](tests/testOut/test4_4.png)

---

## Lines per inch

Like the real 1403 carriage, prt1403 can print at 6 or 8 lines per inch. The default is 6 LPI (66 lines per 11" page, 60 lines of text under the header). With -L/--lpi 8 a page holds 88 lines (80 lines of text under the header), lining up with the 1-80 scale on the right margin of the form. At 8 LPI the characters are squashed vertically so they fit the tighter line spacing while keeping 10 characters per inch.

    prt1403 -s SMALL -L 8 -o example.pdf example.txt

---

## Print multiple files from stdin

The input of prt1403 can be a file or the standard input (stdin). To send a file to prt1403 through stdin, one can use the command:

    prt1403 -o example.pdf - < example.txt

or the command:

    cat example.txt | prt1403 -o example.pdf -

To send multiple files to prt1403 and give them each a seperatorpage with file number, the files have to be separated with a file separator (FS) character. One can use the following command to put FS characters in the stdin stream:

    (cat example1.txt; echo -ne '\x1C'; cat example2.txt; echo -ne '\x1C'; cat example3.txt) | prt1403 -e -o example.pdf -

To get input from the stdin stream and send output to the stdout stream, one can use the command:

    ... | prt1403 -o - - | ...

---

## Print multiple listings from a file

It is possible to print multiple listings, each with their own separator page and number from a single file. In that case, each listing has to be separated from the next listing with a file separator (FS, 0x1C) character. An example can be found at tests/testIn/test5.asc

---

## License

Copyright (c) 2025 by Filip Pynckels

This file is part of the prt1403 project that can be found at
https://github.com/Pynckels/prt1403

prt1403 is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

prt1403 is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with prt1403. If not, see <https://www.gnu.org/licenses/>.

---

## Acknowledgements

***virtual1403*** : This project is inspired by, and uses logic from the virutal1403 project of Matthew R. Wilson that can be found at https://github.com/racingmars/virtual1403

***IBM font*** : This project uses the IBMPlexMono-Regular font. It is licensed under IBMPlexMono-Regular.license

***1403 font*** : This project uses the IBM140310Pitch-Regular-MRW font. It can be found at https://ibm-1401.info/1403Fonts.html#Fonts

---

## Contributors

Thanks to **[Harry6598](https://github.com/Harry6598)** for testing PRT1403 on Windows 7 and for describing the Windows procedure.

Thanks to **[JoeMcMahon](https://github.com/joemcmahon)** co authored by Claude Opus 5.5 for his work on --lpi

Thanks to **[LeslieMurphy](https://github.com/LeslieMurphy)** for his work on --asaCarriageControl and --datefmt.
