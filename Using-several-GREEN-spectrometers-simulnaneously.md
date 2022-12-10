## The problem
Typically on windows system the EnSpectr program is launched via desktop launcher with controller type passed as parameter. For GREEN spectrometer its type is passed to application as --controller='GREEN' command line parameter. The application then find out the spectrometer by scanning USB serial ports matching possible vendor id / device id. Using this mechanism its possible to work with several spectrometers having different controller types. Having several spectrometers of the same type you still can access them by software but its impossible to predict which spectrometer will be used by the program executed via default desktop launcher. Yet its possible to access the particular spectrometer via launcher customized manually. Below we consider the steps needed to create a customized launchers for accessing several GREEN spectrometers connected to the same windows desktop.

## Finding spectrometer serial number
1. Connect the one spectrometer to the computer and disconnect all other spectrometers
2. Open command line terminal window
3. Execute in command line
`es_controller_stm.exe -m GREEN -n`
4. The serial number string is printed to terminal

Repeat this routine for all your spectrometers saving the serial numbers somewhere. You can copy them to the text file open in notepad via clipboard for example.

## Creating the launcher for the particular spectrometer
1. Make a copy of the default launcher. To do it drag default launcher with left mouse button pressed and release it while pressing _Ctrl_ button on keyboard.
2. Rename the copy of the default launcher by right clicking it and selecting **Rename** option in windows context menu. Use whatever name you like so you can locate the customized launcher later.
3. Right click the launcher you just created in (2) and select **Properties** option in windows context menu. In the **Properties** dialog box append **--sn _serial_** to the **Target** field where **_serial_** is the serial number string of the spectrometer you are going to access. Note that **--sn** should be separated by space from other parameters. Typically the resulting **Target** string should look like
`"C:\Program Files (x86)\EnSpectr\Professional\bin\es.exe" --controller='GREEN' --sn 755F6614`

Repeat the above routine for all your spectrometers giving different names to launchers you are creating for accessing different spectrometers. After that you will have separate launcher for each of your spectrometer.
