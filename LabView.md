<p align="center">
<img width="600" height="310" alt="rr_labview_header" src="https://github.com/user-attachments/assets/57906e64-8156-4724-9584-9cdf5866d10e" />
</p>

# Robot Raconteur for LabVIEW Add-on

The Robot Raconteur for LabVIEW Add-on is a product developed by Wason Technology, LLC that adds Robot Raconteur functionality to LabVIEW. The Add-on is installed into LabVIEW, and adds LabVIEW VIs for the Robot Raconteur Core library. The Add-on provides high API coverage, allowing for almost any type of Robot Raconteur client or service node to be implemented using LabVIEW. Unlike the other language bindings, the LabVIEW add-on is a commercial product developed by Wason Technology, LLC and requires a subscription license fee. The add-on has a 30 day trial license. Activation is handled using built-in add-on licensing support in LabVIEW.

Robot Raconteur for LabVIEW is now available on the [NI Tools Network](https://www.ni.com/en/support/downloads/tools-network/download.robot-raconteur-for-labview.html)! 
> The LabVIEW Tools Network is the premier app store equipping engineers and scientists with certified, third-party add-ons to help accelerate productivity and lower project costs. Developed by industry experts, 
these cutting-edge technologies can expand the power of LabVIEW graphical system design software and NI modular I/O hardware. Each third-party product is 
rigorously tested to meet all certification guidelines and ensure compatibility with LabVIEW. With hundreds of software add-ons, the LabVIEW Tools Network is part of a rich community of support to further the successful impact engineers and scientists have on our world.

Install from the NI Tools Network using [VIPM](https://www.vipm.io/package/wason_technology_llc_lib_robot_raconteur_for_labview/).

[Contact Wason Technology, LLC](https://www.wasontech.com/contact-us) with any questions or special orders. Otherwise a credit card based automatic licensing and activation service is available. For tax exempt orders please [Contact Wason Technology](https://www.wasontech.com/contact-us).

The [Getting Started Guide](https://robotraconteur.github.io/robotraconteur/doc/core/latest/getting_started/) contains basic instructions for using the LabVIEW VIs with the other languages. [Examples](https://github.com/robotraconteur/robotraconteur/tree/master/examples) are available in the main repository with the other language examples. The add-on includes a Help file with details on the individual VIs.

## Downloading

**Robot Raconteur for LabVIEW is now part of the default VIPM channel. Simply look for "Robot Raconteur for LabVIEW" in [VIPM](https://www.vipm.io/package/wason_technology_llc_lib_robot_raconteur_for_labview/) and install! (Refresh the packages in VIPM if it is not on the list).

<img width="812" height="597" alt="image" src="https://github.com/user-attachments/assets/cf013dd7-98ff-420e-804b-ac8bf18d926a" />

Alternatively, Robot Raconteur for LabVIEW can be downloaded directly from Wason Technology. Use the following links to download the package for Windows. This package supports both 32 and 64 bit versions of LabVIEW on Windows. LabVIEW versions 2016 and newer are supported.

* [wason_technology_llc_lib_robot_raconteur_for_labview-1.2.4.9.vip](https://files2.wasontech.com/robotraconteur/labview/vip/wason_technology_llc_lib_robot_raconteur_for_labview-1.2.4.9.vip)

## Installation

The add-on is installed using the [VI Package Manager (VIPM)](https://www.vipm.io/download/). The package manager is normally installed along with LabVIEW during the primary installation, but it can also be installed later. The free edition is all that is required to install the add-on. Install and start the VIPM package manager application. LabVIEW should be closed and not be running.

* Select the target installation of LabVIEW to install the add-on.

![rr_lv_addon_install_1](https://github.com/user-attachments/assets/9bbe677e-1ff9-42df-9273-b7681f01ffc5)

* (Optional) Select the menu bar File -> Open Package File(s). Select the downloaded files from the previous section. Skip this step if using the NI LabVIEW Tools Network version.

![rr_lv_addon_install_2](https://github.com/user-attachments/assets/c029823b-3317-4749-88bf-74f177b83ca8)

* Click "Add To Library & Install"

![rr_lv_addon_install_3](https://github.com/user-attachments/assets/b66e4703-cb63-45dc-ad93-a04bf7754014)

* Accept the license agreement

![rr_lv_addon_install_4](https://github.com/user-attachments/assets/f4d2bfa6-bbe0-4044-9002-ea7613830f4a)

* Click Finish. Close and restart LabVIEW if it is still open.

![rr_lv_addon_install_5](https://github.com/user-attachments/assets/2074d77f-6293-47d4-adb0-2a77f882c3eb)

## Licensing the Add-on

After installation, the add-on will be in a 30-day trial state. Licenses will work with all installed versions of LabVIEW on the same machine. To purchase a license, there are two options:

* Purchase using a credit card online for automatic activation for a one year subscription: [Click Here for the online Software Store](https://secure.softwarekey.com/solo/products/ProductOption.aspx?ProdOptionID=39094)
* All other options including tax exempt: [Contact Wason Technology](https://www.wasontech.com/contact-us)

After purchasing using the software store, the receipt will contain a "License ID" and "License Activation Password". This will be used later in the activation process.

* Start LabVIEW. It will show a dialog with the trial status of the add-on. Click "Activate Add-ons". If this does not show automatically, use the Help -> Activate Add-ons menu option in the LabVIEW welcome screen.

![rr_lv_addon_install_6](https://github.com/user-attachments/assets/09336e11-14cf-4489-8224-e13e59a46a97)

* Select "Activate Add-ons"

![rr_lv_addon_install_6](https://github.com/user-attachments/assets/3ff77447-4e3b-41dc-89c1-b9c679cb93b8)

* Select the "Wason Technology Robot Raconteur for LabVIEW" add-on and click "Activate"

![rr_lv_addon_install_7](https://github.com/user-attachments/assets/63334146-4c5f-42b0-8b22-78ddf837d623)

* Select the activation method. If using the software store and have a "License ID" and "License Activation Password", select "Automatically activate through an Internet connection". All other methods, select "Use a telephone to acquire an activation code".

![rr_lv_addon_install_8](https://github.com/user-attachments/assets/e9dee045-6b7c-4b02-82c5-977d0292858f)

* If using a "License ID" and "License Activation Password", enter the information in the table and click "Activate". Follow the rest of the prompts. If an error occurs, [Contact Wason Technology](https://www.wasontech.com/contact-us). See next for all other activations.

![rr_lv_addon_install_9](https://github.com/user-attachments/assets/f29dd6e1-05bb-4d90-b578-f8db7a8f19c9)

* All other activations use codes provided over the phone or through email. Provide the "User Code 1" and "User Code 2" to Wason Technology, and an "Activation Code 1" will be provided. Enter the activation code and press "Activate". (Numbers are blacked out for privacy in sample image).
Follow the rest of the prompts. If an error occurs, [Contact Wason Technology](https://www.wasontech.com/contact-us).

![rr_lv_addon_install_10](https://github.com/user-attachments/assets/ac228345-0cd6-4fa8-8598-87de8a33c098)





