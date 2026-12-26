## Official standalone pico-sdk alongside your repo is required to compile the FW:
2 install - open terminal(root of proj)
cd ..
git clone --recurse-submodules https://github.com/raspberrypi/pico-sdk.git

## Installing pico-sdk:
Open Settings (Ctrl+Alt+S) → Build, Execution, Deployment → CMake
CMake options: -DPICO_SDK_PATH=E:\PROGRAME\arduino_src\clion2025srcs\pico-sdk
Environment field:
• Name: PICO_SDK_PATH
• Value: E:\PROGRAME\arduino_src\clion2025srcs\pico-sdk

## Point PICO_TOOLCHAIN_PATH to the ARM GCC compiler already installed inside your PlatformIO folder:
    dir $env:USERPROFILE\.platformio\packages\toolchain-gccarmnoneeabi


## Install Newer arm-none-eabi-gcc (GCC 12/13) via PlatformIO

Proj terminal: pio pkg install -g -t "platformio/toolchain-gccarmnoneeabi@^1.120301.0"

## Do not forget to Settings → Build, Execution → Deployment → CMake → change Build type from Debug to Release. Otherwise you'll see 22 columns with thin lines of different colors - mostly green & gray 

Exampleof

Cmake options:  

    -DHW_CONFIG=99 -DPICO_BOARD=waveshare_rp2040_zero -DPICO_SDK_PATH=E:/PROGRAME/arduino_src/clion2025srcs/pico-sdk -DPICO_TOOLCHAIN_PATH=C:/Users/Professional/.platformio/packages/toolchain-gccarmnoneeabi

Environment:git add .

    PICO_SDK_PATH=E:\PROGRAME\arduino_src\clion2025srcs\pico-sdk


## B. Adjusting Horizontal / Vertical Sync Porch Offsets in pico-infonesPlus

If a TV has no overscan toggle or still shifts the 640×480 DVI raster slightly left/right/up/down, you can shift the DVI timing porches in code:
• Search CLion (Ctrl+Shift+F) for dvi_timing_640x480p_60hz (in pico_lib/dvi/dvi_timing.c or FrensHelpers.cpp).
• In dvi_timing_640x480p_60hz, horizontal centering is controlled by h_front_porch and h_back_porch (keep h_front_porch + h_back_porch constant—for example, decreasing h_front_porch by 8 and increasing h_back_porch by 8 shifts the picture left/right without changing pixel clock), and vertical centering is controlled by v_front_porch and v_back_porch.
• Also check the on-screen pico-infonesPlus Settings / Video menu once you have a controller + SD card connected—pico-infonesPlus includes built-in screen scaling and horizontal/vertical offset options saved per-game or globally!