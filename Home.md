Welcome to the calixto-rz-atf wiki!

## Host system requirements

### Prepare the compiler toolchain

>Go to this [link](https://bitbucket.org/calixtolinuxplatform/calixto-rzg2-toolchain/wiki/Home) to setup the compiler

>Clone the atf repository 

```shell
git clone https://github.com/eaglelinuxplatform/calixto-rz-atf.git
```
## Building the ATF

```shell
cd calixto-rz-atf
```
> Now go to current branch
```shell
git checkout v2.7/rz
```

>Build Commands: ATF (release) can be built by giving the following command:

```shell
make -j$(nproc) PLAT={plat} BOARD=CALIXTO_{CHIP}_{SOM}_{DDR} all #platform should be g2l/v2l based on the chip you select
```
>[!Note]
> * plat values are g2l,v2l
> * DDR values are 1GB,2GB
> * SOM values are OPTIMA,VERSA
> * CHIP values are RZG2L,RZV2L


>ATF (debug) instead:

```shell
make -j$(nproc) PLAT={plat} BOARD=CALIXTO_{CHIP}_{SOM}_{DDR} DEBUG=1 all   #platform should be g2l/v2l based on the chip you select
```
>[!Note]
> * plat values are g2l,v2l
> * DDR values are 1GB,2GB 
> * SOM values are OPTIMA,VERSA
> * CHIP values are RZG2L,RZV2L

>Binaries (bl2.bin and bl31.bin) are located in the build/g2l/release|debug folder.
We have to combine bl2.bin with boot parameters, we can use this simple bash script to do that:

[bootp.sh](https://github.com/eaglelinuxplatform/calixto-rz-atf/blob/v2.7/rz/build/g2l/release/bootp.sh)

>run this script by using 

>if this script is not available in the folder then copy the contents of the script and make a .sh file and run it.

```shell
./bootp.sh
```

## Make the fip creation tool:

```shell
cd tools/fiptool
make -j$(nproc) plat={plat} 
```
>[!Note]
> * platform should be g2l/v2l based on the chip you select

## Creating image

>Now we can create the fip file by combining the bl31.bin and u-boot.bin (refer to this section and copy the .bin in the ATF root folder):

```shell
cd ../..
tools/fiptool/fiptool create --align 16 --soc-fw build/{plat}/release|debug/bl31.bin --nt-fw u-boot.bin fip.bin
```
>[!Note]
> * platform should be g2l/v2l based on the chip you select

>bl2_bp.bin and fip.bin are the files that have to be programmed using Flash Writer. Actually .srec may be more handy, they can be converted by using the following commands:

```shell
${CROSS_COMPILE}objcopy -I binary -O srec --adjust-vma=0x00011E00 --srec-forceS3 bl2_bp.bin bl2_bp.srec
${CROSS_COMPILE}objcopy -I binary -O srec --adjust-vma=0x00000000 --srec-forceS3 fip.bin fip.srec
```
>ATF BL2 is what you more often might need to debug, since this is the part that includes most of the system specific options. Obviously it is possible to use the various log options (INFO, NOTICE, DEBUG, etc), however especially during the first stages or if something is difficult to catch, it might be just more convenient to use a JTAG debugger and OpenOCD. In this way you do not need to reflash the bootloaders every time since the new image is just loaded in the internal RAM directly. 