Buildroot를 이용해서 i.MX6에 Qt, 그리고 관련된 하드웨어 가속을 사용하도록 설정하는 방법을 설명한다. Buildroot 버전은 2017.02.9(LTS)를 사용했다.

# Qt

간단한 GUI를 구현하기에 충분하다.

```
Target packages  --->
    Fonts, cursors, icons, sounds and themes  --->
    [*] DejaVu fonts
    [*]   mono fonts
    [*]   sans fonts
    [*]   serif fonts
    [*]   sans condensed fonts
    [*]   serif condensed fonts
    Graphic libraries and applications (graphic/text)  --->
    [*] Qt5  --->
            Qt5 version (LTS (5.6))  --->
        -*- qt5base
        [*]   Approve free license
        [*]   Compile and install examples (with code)
        [*]   gui module
        [*]     widgets module
        (linuxfb) Default graphical platform
        [*]     fontconfig support
        [*]     GIF support
        [*]     JPEG support
        [*]     PNG support
        [*]     Enable Tslib support
```

이 환경대로면 예시 프로그램이 루트 파일 시스템에 포함된다. 아래 명령으로 실행해보자.

```
$ /usr/lib/qt/examples/gui/analogclock/analogclock
```

혹은

```
$ /usr/lib/qt/examples/widgets/painting/concentriccircles/concentriccircles
```

# Qt EGLFS

EGLFS이 무엇인지는 [Qt for Embedded Linux](http://doc.qt.io/qt-5/embedded-linux.html) 참조.

[**Qt**](#qt)를 선행하고 진행한다.

i.MX6 GPU Vivante 모듈을 탑재한 커널을 사용하거나 [**Kernel Module for i.MX6 GPU with Buildroot**](#kernel-module-for-imx6-gpu-with-buildroot)를 병행해야 한다.

```
Target packages  --->
    Graphic libraries and applications (graphic/text)  --->
    [*] Qt5  --->
        -*- qt5base
        (-device linux-imx6-g++) Custom configuration options
        [*]   gui module
        -*-     widgets module
        -*-     OpenGL support
                  OpenGL API (OpenGL ES 2.0+)  --->
        [*]     eglfs support
        (eglfs) Default graphical platform
    Hardware handling  --->
    [*] Freescale i.MX libraries  --->
            i.MX platform (imx6q)  --->
        [*] imx-gpu-viv
        [*]   install examples
```

필요하면 여기에 `qt53d`나 `opengl module`을 추가한다.

하드웨어 가속을 시험하려면 아래 명령을 실행해보자.

```
$ /usr/share/examples/viv_samples/vdk/tutorial7
```

EGLFS를 시험하려면 아래 명령을 실행한다.

```
$ /usr/lib/qt/examples/gui/analogclock/analogclock -platform eglfs
```

이 문서를 잘 따랐다면 실행 인자 `-platform eglfs`는 없어도 된다. 단지 EGLFS가 제대로 동작하는지 확인하는 용도다.

OpenGL을 시험하려면 아래처럼 명령한다.

```
$ /usr/lib/qt/examples/opengl/hellowindow/hellowindow
```

Qt 3D를 시험하려면 아래처럼 명령한다.

```
$ /usr/lib/qt/examples/qt3d/wireframe/wireframe
```

# Qt Multimedia

[**Qt EGLFS**](#qt-eglfs)와 [**Kernel with Buildroot**](#kernel-with-buildroot)를 선행하고 진행한다.

```
Target packages  --->
    Audio and video applications  --->
    [*] gstreamer 1.x
    -*-   gst1-plugins-base  --->
    	[*] audioconvert (mandatory for audio playback)
    	[*] playback
    	[*] audioresample (mandatory for audio playback)
        [*] alsa (mandatory for audio playback)
    [*]   gst1-plugins-good  --->
        [*] audioparsers
        [*] autodetect
        [*] avi (*.avi video)
        [*] isomp4
        [*] matroska
    [*]   gst1-plugins-bad  --->
        [*] videoparsers
    [*]   gst1-imx  --->
    	[*] imxipu
        [*] uniaudiodec		
        [*] imxvpu
    Graphic libraries and applications (graphic/text)  --->
    [*] Qt5  --->
        [*] qt5multimedia
        [*] qt5quickcontrols
        [*] qt5quickcontrols2
    Hardware handling  --->
    [*] Freescale i.MX libraries  --->
        [*] imx-codec
        [*] imx-vpu
    Libraries  --->
        Multimedia  --->
        [*] libimxvpuapi
```

멀티미디어 관련해서 Qt C++은 하드웨어 가속을 사용하지 않는다. 하드웨어 가속은 Qt Quick으로 구현해야 동작한다.

시험하려면 아래처럼 명령한다.

```
$ /usr/lib/qt/examples/multimedia/video/qmlvideo/qmlvideo
```

# Kernel with Buildroot

커널을 따로 빌드하지 않고 Buildroot에서 빌드하도록 한다.

```
Kernel  --->
[*] Linux Kernel
      Kernel version (Custom version)  --->
(3.10.53) Kernel version
      Kernel configuration (Using an in-tree defconfig file)  --->
(imx_v7_imja) Defconfig name
      Kernel binary format (uImage)  --->
      Kernel compression format (gzip compression)  --->
(0x10008000) load address (for 3.7+ multi-platform image)
[*]   Build a Device Tree Blob (DTB)
        Device tree source (Use a device tree present in the kernel)  --->
(imx6q-terra-imja) Device Tree Source file names
```

빌드 전에 환경 변수 **LINUX_OVERRIDE_SRCDIR**를 커널 소스 코드 파일 경로로 설정한다.

```
$ export LINUX_OVERRIDE_SRCDIR=/work/qt-imja/kernel/linux-imx6_3.10.53
```

# Kernel Module for i.MX6 GPU with Buildroot

[**Kernel with Buildroot**](#kernel-with-buildroot)를 선행하고 진행

```
Target packages  --->
    Hardware handling  --->
    [*] Freescale i.MX libraries  --->
    	[*] kernel-module-imx-gpu-viv
```

모듈 탑재는 아래와 같다.

```
$ modprobe galcore
```

