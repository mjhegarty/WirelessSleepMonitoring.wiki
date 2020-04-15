### Overview
Usually I just write my code using [neovim](https://github.com/neovim/neovim) then compile on the command line using something like gcc, but for embedded systems you need to compile for a instruction set and architecture other than the one you are coding on. This can get very confusing very quickly, so I highly recommend using an IDE for this type of stuff. We found that [MCUXpresso](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE) is usable and has support for our hardware and software so that is what we went with. 


### Steps for Windows
1. Follow [this](https://mcuxpresso.nxp.com/en/welcome) link to the MCUXpresso SDK website to download the SDK. Click select development board, sign in(which is a real pain), then search for the following board: TWR-KV58F220M then click the build button.
     - 1.1. An install screen will show up asking which packages you want. Select only the base package and Amazon's FreeRTOS, then hit download SDK. This might take a little while.This will give you a zip folder full of code for our particular board.
2. Follow [this](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE) link to the MCUXpresso IDE. Then click download and go through a couple of links to get the installer .exe file. Run that.
3. Launch the newly installed MCUXpresso IDE, then drag and drop your zip file that you downloaded in step 1 into the window at the bottom called Installed SDKs see [link](https://www.nxp.com/pages/mcuxpresso-ide-importing-mcuxpresso-sdk:TIP-MCUXPRESSO-IDE-IMPORTING-SDK) if you can't figure this out.
   - 3.1. A configuration screen will pop up asking which packages you would like to install. Check off the following choices then hit finish:
     - FreeRTOS under Operating Systems
     - ADC, i2c_freertos, and uart_freertos under drivers.
