# Xbox Wireless Adapter (Model 1713) - Windows 11 Driver Fix

![Xbox Wireless Adapter](Screenshots/0.png)

Windows 11 does not automatically install the driver for the Xbox Wireless Adapter (Model 1713). The device will appear as "XBOX ACC" with a warning symbol in Device Manager. This guide provides a simple fix.

---

## Method 1: Use the Included Driver (Recommended)

The driver files are already included in the `Driver` folder of this repository. Skip to [Installing the Driver](#installing-the-driver) below.

---

## Method 2: Download from Microsoft

If you prefer to download the driver directly from Microsoft:

**Direct download link:**
```
https://catalog.s.download.windowsupdate.com/d/msdownload/update/driver/drvs/2015/12/20810869_8ce2975a7fbaa06bcfb0d8762a6275a1cf7c1dd3.cab
```

**Alternative:** Visit the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=Xbox%20Wireless) and download the 212 KB file named "Microsoft - Other hardware - Xbox Wireless Adapter for Windows" (should be the first result).

After downloading, double-click the `.cab` file to open it:

![Opening the .cab file](Screenshots/1.png)

Copy all contents to a separate folder:

![Extracting contents](Screenshots/2.png)
![Contents of the .cab file](Screenshots/3.png)

---

## Installing the Driver

1. Open **Device Manager** (right-click Start button > Device Manager)

![Opening Device Manager](Screenshots/4.png)

2. Expand **Other devices** - you should see "XBOX ACC" with a warning symbol

![XBOX ACC with warning symbol](Screenshots/5.png)

3. Right-click **XBOX ACC** and select **Update driver**

![Update driver option](Screenshots/6.png)

4. Select **Browse my computer for drivers**

![Browse my computer for drivers](Screenshots/7.png)

5. Select **Let me pick from a list of available drivers on my computer**

![Let me pick from a list](Screenshots/8.png)

6. Click **Next**

![Next](Screenshots/9.png)

7. Click **Have Disk...**

![Have Disk button](Screenshots/10.png)

8. Click **Browse** and navigate to the driver folder (either the included `Driver` folder or where you extracted the .cab file)

![Browse to folder](Screenshots/11.png)

9. Select the **mt7612us.inf** file and click **Open**

![Select .inf file](Screenshots/12.png)

10. Click **OK**, then click **Next**

![Confirming driver selection](Screenshots/13.png)

![Installation progress](Screenshots/14.png)

11. Windows should display: **"Windows has successfully updated your drivers"**

![Success message](Screenshots/15.png)

12. In Device Manager, the device properties should now show: **"This device is working properly"**

![Device working properly](Screenshots/16.png)

You're all set! Your Xbox Wireless Adapter should now be fully functional.

---

## Troubleshooting

- **Driver installation fails:** Make sure you extracted all files from the .cab to the same folder
- **Device still not working:** Try unplugging and replugging the adapter after driver installation
- **"Driver not signed" warning:** Click "Install this driver software anyway" - the driver is from Microsoft and is safe

## Driver Files

The `Driver` folder contains:
- `mt7612us.inf` - Driver installation file
- `mt7612us.sys` - Driver system file
- `mt7612us.cat` - Driver catalog (signature)
- `FW_ACC_00U.bin` - Firmware binary