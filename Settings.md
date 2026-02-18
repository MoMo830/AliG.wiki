# Settings Guide

The Settings page allows you to define the hardware constraints of your CNC machine and customize the software interface. These parameters are essential for the G-Code generator and the simulation engine.

## 1. Machine Parameters

### Line Step / Resolution (mm)
This is the "vertical resolution" of your project. It defines the distance between each horizontal pass of the laser.

* **Optimal Setting:** This value should ideally match your laser's physical beam spot size (typically between **0.1mm and 0.15mm** for most diodes).
* **The Focus Factor:** The ideal setting depends heavily on your **laser focus**. A perfectly focused laser allows for a finer step, while a slightly out-of-focus beam will require a larger step to cover the surface.
* **Too Low:** If the Line Step is too small, the laser passes will overlap excessively. This results in a **much darker image**, loss of detail, and potential over-charring of the wood fibers due to accumulated heat.
* **Too High:** If the Line Step is too large, you will see **visible gaps or white "striped" zones** between the passes where the material remains unmarked, leading to a faded and inconsistent result.
  
### DPI (Dots Per Inch)
This parameter defines the horizontal resolution of your engraving. While the Line Step controls the vertical spacing between passes, the DPI determines how many individual laser pulses occur along each horizontal line.
* X-Axis Resolution: Adjusting the DPI directly changes the density of points on the X-axis. A higher DPI results in more concentrated laser pulses per inch, increasing the level of horizontal detail.
* Risk of Overloading: Be cautious with excessively high values. A DPI that exceeds your laser's physical capabilities or the material's thermal threshold can overload the engraving area, leading to excessive heat buildup and a charred appearance.
* Hardware Limitations: Beyond the material, an extremely high DPI can overload the controller board. Forcing the processor to handle too many instructions per second may cause "stuttering," buffer underuns, or communication timeouts, potentially ruining the job. It also significantly increases processing time without necessarily improving visual quality.

### Thermal Correction
The Thermal Correction setting adjusts the power ramp of your laser. By increasing this coefficient, you slow down the power rise, keeping the laser at lower intensities for a longer range of gray tones. This prevents premature wood carbonization and preserves subtle details in highlights and mid-tones, ensuring that high power is only reached for the deepest blacks.

### Min Power (%)
Sets the power level for the lightest parts of your image. Since every material (wood types, MDF, etc.) has a different combustion threshold, this setting ensures the laser is already at its "starting point" for the first level of gray, preventing "dead zones" in the highlights.

### Max Power (%)
Defines the upper power limit for the darkest pixels. Adjust this based on your laser's wattage and the material's density. The goal is to achieve a deep black without deep charring or structural damage to the wood fibers.

### Laser latency/delay (ms)
M67 commands and Laser drivers have internal delays. Therefore, there's a parameter to take this into account. In my build, at a feedrate of 3000mm/min, the ideal setting is **11.5 ms**. If this parameter is not correctly set, you will experience blur as the engraved lines will not align.

### Premove /Overscan (mm)
Premove adds an overscan to allow your machine to reach a constant velocity before the laser starts engraving, ensuring consistent power delivery.

## 2. UI Preferences
Personalize the workspace for better visibility or comfort.

* **Theme Selection**: Toggle between Dark, Light, and System modes (powered by CustomTkinter).
<!-- * **Scaling Factor**: Adjust the UI element sizes for high-resolution displays (4K/Retina).-->
* **Default Language**: Choose the primary interface language (English or French).

## 3. Configuration File (`alig_config.json`)
All settings are automatically saved in a JSON file located in the application's root directory. 

> **Technical Note**: It is recommended to use the UI to modify these settings. However, advanced users can manually edit the `.json` file. Ensure the application is closed before manual editing to avoid overwriting conflicts.