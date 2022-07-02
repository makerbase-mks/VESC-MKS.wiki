# Makerbase VESC75 Series Upgrade Instructions

Phase filering is not available for MKSESC75!

Please turn off the phase filter function and choose "false" in vesc_tool when use firmware version on or above 5.3 (VESC_TOOL 3.01). 

Without turning off the phase filter will result in esc damage. 

Please do not restore the default parameters when using the wizard interface.

## Upgrade firmware

1. Click “AutoConnect” to connect the MKSESC mainboard, as shown in the figure below.

![](https://github.com/makerbase-mks/VESC-MKS/blob/main/Image/Makerbase%20VESC75%20Series%20Upgrade%20Instructions/%E5%9B%BE%E7%89%871.png)

2. Click "Firmware", as shown in Figure 1 below;

3. Select "Bootloader", as shown in Figure 2 below;

4. Click Download, as shown in Figure 3 below.

![](https://github.com/makerbase-mks/VESC-MKS/blob/main/Image/Makerbase%20VESC75%20Series%20Upgrade%20Instructions/%E5%9B%BE%E7%89%872.png)

5. Select "Included Files", as shown in Figure 4 below;

6. Check "Show non-default firmwares", as shown in Figure 5 below;

7. Select "VESC_default_no_hw_limits.bin", as shown in Figure 6 below;

8. Click Download, as shown in Figure 7 below.

![](https://github.com/makerbase-mks/VESC-MKS/blob/main/Image/Makerbase%20VESC75%20Series%20Upgrade%20Instructions/%E5%9B%BE%E7%89%873.png)

## Change setting

1. After upgrading the MKSESC 75 series ESC firmware to the latest V6.0 firmware;

2. Click "FOC", as shown in Figure 1 below;

3. Click "Filters", as shown in Figure 2 below;

4. Set the "Phase Enable Filters" selection to: FALSE, as shown in Figure 3 below;

5. Write the configuration as shown in Figure 4 below.

![](https://github.com/makerbase-mks/VESC-MKS/blob/main/Image/Makerbase%20VESC75%20Series%20Upgrade%20Instructions/%E5%9B%BE%E7%89%874.png)

## Calibrate the motor

1. The first step to enter the parameter setting interface, whether it is dual drive or single drive, as shown in Figure 5 below, select "NO".

![](https://github.com/makerbase-mks/VESC-MKS/blob/main/Image/Makerbase%20VESC75%20Series%20Upgrade%20Instructions/%E5%9B%BE%E7%89%875.png)

2. Detect FOC parameters: double-drive ESCs are ticked, single-drive ESCs can be ticked or not, as shown in Figures 6 and 7 below.

![](https://github.com/makerbase-mks/VESC-MKS/blob/main/Image/Makerbase%20VESC75%20Series%20Upgrade%20Instructions/%E5%9B%BE%E7%89%876.png)

3. Complete motor calibration.

![](https://github.com/makerbase-mks/VESC-MKS/blob/main/Image/Makerbase%20VESC75%20Series%20Upgrade%20Instructions/%E5%9B%BE%E7%89%877.png)

Makerbase VESC75 series upgrade completed.












