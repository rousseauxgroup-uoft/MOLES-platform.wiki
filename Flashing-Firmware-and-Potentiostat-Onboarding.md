## What You'll Need
- Installed [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) (free software but requires sign-up)
- [USB-A to microUSB cable](https://a.co/d/02TIOykx). Make sure the cable you're using supports data transfer in addition to charging.
- [Digital multimeter, preferably with alligator leads](https://a.co/d/00V70WZv), with at least 0.1 mA and 0.001 V resolution.
- [Resistor](https://a.co/d/0dlUqCdy), e.g. 100 Ω, used as a dummy cell during calibration. A local electronics hobbyist shop may sell resistors in smaller packs.

## Flashing Firmware
1. Launch the STM32CubeProgrammer application.
2. Connect the potentiostat device to the computer while holding down the button marked **SW1** on the circuit board. This boots the device into bootloader mode.
3. In STM32CubeProgrammer, select the connection type to **USB** in the dropdown menu:
<img width="656" height="406" alt="STMbootloader" src="https://github.com/user-attachments/assets/857ea0b0-e574-41af-bb2b-f4506f46b6b2" />

4. Click the refresh (🔄) button - you should now see a USB port listed (USB1, USB2, USB3, etc.) *Note: when flashing multiple potentiostats, you can set all of them into bootloader mode and connect them simultaneously.*
5. Click **Connect** open a USB device firmware upgrade (DFU) connection to the given port. 
6. Click **Open file** and select the potentiostat firmware binary file (firmware/prebuilt/potentiostat.bin).
7. Click **Download**, wait for the binary file to be downloaded, and then click **Verify** to check the integrity of the file transfer.
8. Click **Disconnect**. If you have multiple potentiostats connected in bootloader mode, select the next USB port and repeat steps 5–8.
9. After disconnecting, power cycle the potentiostat by unplugging and replugging its USB connection. You should see an LED light light up.

## Potentiostat Onboarding and Calibration
1. Run the MOLES launcher (after `pip install`) using command `moles`.
2. Launch the **Settings** app. You can select your desired folders to which MOLES will save experimental data. Once finished, you can close the window to exit. 
2. Launch the **Onboarding** app. You should see all the potentiostats listed according to their USB serial port IDs. If not, click **Rescan**.
3. You can name each potentiostat however you like - this name will be tied to the unique USB serial number for that device, and this along with calibration factors are saved in your home directory under `.moles/potentiostats.csv`.
4. To calibrate the potentiostat *current* output, connect the working and counter/reference leads to a multimeter (in ammeter mode) and a dummy resistor in series. Click **Calibrate I** and follow the on-screen prompts. After the final test current mA, a linear regression plot is made and the unique slope/intercept values for the board are saved.
5. To calibrate potentiostat *voltage* output, connect the working and counter/reference leads to a dummy resistor in series, and a multimeter (in voltmeter mode) across the resistor in parallel. Click **Calibrate V** and follow the on-screen prompts. 
6. Repeat the calibration process for each connected board. When finished, close the onboarding window. You can now perform electrolysis and electroanalysis experiments!