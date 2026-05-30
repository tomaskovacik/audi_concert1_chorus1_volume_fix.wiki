# Installation of Arduino and STM32 support (official STMicroelectronics core)

 - Follow the instructions for your OS: [Getting Started with Arduino](https://www.arduino.cc/en/Guide/HomePage)

 - Open Arduino IDE, then go to **File → Preferences**

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_preferencies.png)

 - In the Preferences dialogue click the **edit** icon next to "Additional Boards Manager URLs:" and add the official STMicroelectronics board manager URL:
   ```
   https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json
   ```

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_preferencies2.png)

 - Click **OK** in all dialogues and open Boards Manager (**Tools → Board → Boards Manager**)
 - Search for **stm32** and install **STM32 MCU based boards by STMicroelectronics** (version 2.12 or newer), then click **Close**.

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_preferencies3.png)

 - Install the **FlexWire** library: go to **Tools → Manage Libraries**, search for **FlexWire** and install it.