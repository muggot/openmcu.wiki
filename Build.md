> OpenMCU.ru succesfully builds under most linux distributions (x86 or x86_64 architecture) and freebsd (only x86).

1) preparing:
- get source code of ffmpeg 0.10.2 or 0.10.3 (in other version - not work!) and latest x264;
- get ptlib и h323plus from this repositories;
- unpack them all into the /root directory;
- check dependencies - you will need: yasm, binutils, bison, mpfr, flex, sofa-sip 1.12 (already installed in many distributions, e.g. in Slackware 13.37);
- you must have no ptlib, openh323, h323plus present in system to avoid version conflicts, so check and remove them before continue;

2) patching, extracting codecs:
- extract folders openmcu_43, H.263-1998.3 and G7231 from p42 into /root folder;
- extract folders SILK_B40 and H.264_123 from p43 into /root folder;
- rename "openmcu_4x" to "openmcu" in /root directory;

3) building x264: in x264 directory:
`./configure --enable-shared && make && make install`

**Note** for freebsd you have to type 'gmake' instead of 'make'.

4) building ptlib: in ptlib directory:
`./configure --enable-shared && make opt && make install`
Note: some time, conflikt with ssl and odbc library. Use  
`./configure --enable-shared --disable-openssl --disable-odbc && make clean && make opt && make install`

If  vedeodev.h not found - create symlynk `ln -s /usr/include/linux/videodev2.h /usr/include/linux/videodev.h`

5) building ffmpeg: in ffmpeg directory:
`./configure --enable-shared && make && make install`

6) building h323plus: in h323plus directory:
`./configure --enable-shared && make opt && make install`

7) building sofia-sip library:
wget http://downloads.sourceforge.net/project/sofia-sip/sofia-sip/1.12.11/sofia-sip-1.12.11.tar.gz 
extract archive.
`./configure && make && make install` 

8) building video codecs:
- in H.264_123 directory:
`make`

copy resulting file .so into /usr/local/lib64*/ptlib/codecs/video directory (create it manually);
- in H.263-1998.3 directory:
`make`
copy resulting file .so into /usr/local/lib64*/ptlib/codecs/video directory;
* if you linux distribution built for x86_64 architecture;

9) building audio codecs:
- in each directory: G7231, G722, SILK_B40 run:
`make`

and copy resulting .so files into /usr/local/lib64*/ptlib/codecs/audio directory (create it manually);
- in h323plus/plugins/audio/ECG* directories:
`make`

copy resulting .so files into /usr/local/lib64*/ptlib/codecs/audio directory;
> Warning! ECG* codecs are only for test. If you want to use it in commercial, you must buy them from imtelephone.com.
* if you linux distribution built for x86_64 architecture;

10) building openmcu:
- make:
`ldconfig`

- in openmcu directory:
`make opt`

If building of these components there are any errors, try setting environment variables:

`# export PTLIBDIR=/root/ptlib`
`# export OPENH323DIR=/root/h323plus`

or check patches in Makefile: **STDCCFLAGS**

11) preparing work directory for OpenMCU:
- copy into dedicated folder (manually created, e.g. /openmcu or /opt/openmcu):
* binary file openmcu (from openmcu/obj_* directory);
* files *.wav, *.conf, quote.txt, template.html, Russo_One.ttf from "openmcu" directory;
* directory "tools" from "openmcu" directory.

12) running the daemon:
- to run OpenMCU in 'program' mode type:
`./openmcu -x`

- in daemon mode:
`./openmcu -d`

13) final settings:
- point web browser to: http://openmcuserver:1420/ where openmcuserver is the name or IP of the server;
- click "Parameters", check "Force split screen video" and accept;
- .ini file will be saved to ~/.pwlib_config/.ini by default, you may override it with option -i when you're starting the daemon, e.g:

`./openmcu -d -i /path.to.openmcu/openmcu.ini`

- .ini file saving works time to time, so please save it only at the first time (by clicking "Accept") and then edit manually;

That's all. Now you may work with OpenMCU.