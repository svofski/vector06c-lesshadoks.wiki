LES SHADOKS POMPAIENT
=====================
Comment et quoi pompaient-ils?

```
    ESP12F        SD CARD       I/O EXTENDER -- JOYSTICKS
      |_____________|________________|
      |
    FPGA SoC  ----- SDRAM 8MB
      |
  Вектор-06ц ВУ
```

ESP12F Roles
============
ESP12F has approx 2MB of SPIFFS-managed space. FPGA configuration takes roughly 360kB.

1. FPGA configurator
2. Extra data storage (for example a floppy image with basic utilities and a default edd image)
3. User interface with floppy emulator via web pages
4. Uploads floppy images to floppy emulator

Initial Boot Procedure
======================
1. ESP12F contains .rbf marked as boot image via the file manager
2. When turned on, it finds the boot rbf, becomes SPI master, and sends it to FPGA using PS mode
3. After sending the image ESP12F relinquishes SPI bus control and becomes SPI slave.
4. FPGA immediately begins handling Kvaz 
5. FPGA boots floppy emulator SoC, serves FDC requests on VU ports $18-$1C
6. FPGA becomes SPI master
7. FPGA polls ESP at regular intervals to check for data to be loaded into SDRAM
8. FPGA queries ESP for .edd image and initialises kvaz contents if such image exists

Floppy Data
===========
Floppy data can be sourced from two locations:
1. SD Card from a selectable .fdd image
2. SDRAM, can hold ~9 images next to 256K .edd at 0

SD Card floppy interaction is identical to that of vector06cc:
 * Select image
 * Requests from wd1793.v are served by SoC
 * Data exchange via ``bufmem``
 * Data transfer between bufmem and SD via ``dma_rw``

SDRAM is mapped onto the SoC address space as 256 32K pages at address $5000 ($5000-$7fff). 
 * disk # is mapped to SDRAM pages (e.g. disk 0 starts at page 8)
 * Requests from wd1793 are served by SoC
 * Data exchange via ``bufmem``
 * Data transfer between bufmem and SDRAM using CPU (1st milestone), dma_sdram (2nd milestone)

Direct SDRAM Upload 
====================
1. User opens disk image management page (probably the top page)
2. User drag and drops, or selects file, initiates disk image upload.
3. FPGA polls EPS12F at regular intervals. 
4. ESP12F presents data to FPGA via SPI. Header indicates upload type and slot (edd, disk drive #)
5. FPGA stores data in SDRAM page

Indirect KARTOTEKA Upload
=========================
This part requires adding some api to kartoteka to enable ESP to interact with it and present data in the UI.

1. User indicates a kartoteka page to pull the data from
2. ESP initiates a direct request to kartoteka, then uploads to SDRAM as in case of SDRAM Upload

SDRAM Arbitrage
===============
Priority levels (highest to lowest)
1. VU-bus has weird signalling and accepts no waiting. 
2. SDRAM Refresh
3. SoC

SDRAM access time for SoC estimated between 6.6..14 us, 140kB/s worst case scenario. Probably can be improved by using short bursts, allocating more time slots.

User interface
==============
**Floppy jockey** /

This is the main page:

  * Disks 
    * 2 (4?) floppy-shaped drop zones for drag-n-dropping .fdd images. 
    * A click on each floppy opens select file dialog.
    * A download icon on each initiates .fdd image download to computer.
    * A deep browse button which allows navigation to kartoteka.
  * EDD icon. .edd image can be uploaded or downloaded.
  * HDD manager: TBD
  * Links
    * WiFi setup page
    * FPGA configuration and persistent images
    * Firmware update page

**Firmware update**: /flash

Simple interface to update ESP12F firmware (implemented)

**FPGA and persistent disk images**: /fpga 

A file manager that allows upload, deletion and selection of .rbf, .edd and .fdd files.
NB: not advisable to peruse this feature too much because of flash wear

** WiFi setup page**: /wifi

Wifi scan/password/station mode.
