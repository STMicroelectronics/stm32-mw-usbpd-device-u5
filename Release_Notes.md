


# Release Notes for
# <mark>STM32 USB-C Power Delivery U5 Device Driver</mark>
Copyright &copy; 2020 STMicroelectronics\

[![ST logo](_htmresc/st_logo_2020.png)](https://www.st.com)

# Purpose

The USB-PD device driver provides a set of functions to manage the physical layer (i.e. low level of the type C state machine and low level of message transport). This includes :

- Type C state machine: SRC, SNK or DRP

- Physical layer : message handling SOP, SOP', SOP'', HARDRESET, ...

- Timer server to handle GOODCRC, PRL repetition timing

The USB-PD library is developed following the Universal Serial Bus Power Delivery Specification Revision 3.0, V2.0 (August 29, 2019) and Universal Serial Bus type-C Cable 
and Connector Specification, Revision 2.0 (August, 2019).

# Update History
<label for="collapse-section10" aria-hidden="true">v3.3.3 / 01-Dec-2026</label>
<div>

## Main Changes

  Headline
  ----------------------------------------------------------
  Low power mode fixes: Type-C events now wake up the port
  Weak callback USBPD_HW_IF_TypeCEventDetected added to notify the application of a Type-C event
  VBUS de-initialization added in error recovery
  Rp/Rd soft trimming applied to the updated list of device IDs and revisions

## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v4.3.3

</div>

<label for="collapse-section9" aria-hidden="true">v3.3.2 / 08-May-2026</label>
<div>

## Main Changes

  Headline
  ----------------------------------------------------------
  SW_Security_Level.md file added

## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v4.3.3

</div>

<label for="collapse-section8" aria-hidden="true">v3.3.1 / 25-Sep-2025</label>
<div>

## Main Changes

  Headline
  ----------------------------------------------------------
  SLA0044 Legal terms updated to latest revision (Rev 6 / October 2025)

## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v4.3.2

</div>

<label for="collapse-section7" aria-hidden="true">v3.3.0 / 09-Aug-2023</label>
<div>

## Main Changes

### Maintenance release

## Contents
**Fixed bugs list**

  Headline
  ----------------------------------------------------------
  Fix to avoid potential issues when AMS is interrupted
  Fix definition of FRSTX pins for series using only a common pin for both CCx
  Addition of DMA secure configuration in case of secure application
  Protect DMA init function definition in case of lib no-PD used
  CodeSpell and MCUAstyle corrections

## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Development Toolchains and Compilers


- IAR Embedded Workbench for ARM (EWARM) toolchain V8.50.6
- RealView Microcontroller Development Kit (MDK-ARM) toolchain V5.32
- STM32CubeIDE v1.8.0

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v4.1.0

</div>

<label for="collapse-section6" aria-hidden="true">v3.2.0 / 18-Nov-2022</label>
<div>

## Main Changes

### Maintenance release

## Contents
**Fixed bugs list**

  Headline
  ----------------------------------------------------------
  Fix false FRS detection when detached or no contract negotiated
  UCPD new software trimming procedure in Cobra2M rev C
  Low Power implementation on USBPD SRC applications
  Fix wrong definition of #define UCPDFRS_INSTANCE0_FRSCC2 in usbpd_devices_conf_template.h
  CodeSpell and MCUAstyle corrections

## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Development Toolchains and Compilers


- IAR Embedded Workbench for ARM (EWARM) toolchain V8.50.6
- RealView Microcontroller Development Kit (MDK-ARM) toolchain V5.32
- STM32CubeIDE v1.8.0

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v4.1.0

</div>

<label for="collapse-section5" aria-hidden="true">v3.1.0 / 17-Dec-2021</label>
<div>

## Main Changes

### Maintenance release

## Contents
**Fixed bugs list**

  Headline
  ----------------------------------------------------------
  Update of FRS pins definition in usbpd_devices_conf_template.h file
  Optimize two tone merge test on LeCroy (TD.PD.PHY.ALL.05)
  Correct comments for UCPD1_CC1 and UCPD1_CC2 pins initialisation
  Update FRS event reception processing (protected under _FRS flag)
  CodeSpell and MCUAstyle corrections

## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Development Toolchains and Compilers


- IAR Embedded Workbench for ARM (EWARM) toolchain V8.50.6
- RealView Microcontroller Development Kit (MDK-ARM) toolchain V5.32
- STM32CubeIDE v1.8.0

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v4.1.0

</div>


<label for="collapse-section4" aria-hidden="true">v3.0.0 / 06-Apr-2021</label>
<div>

## Main Changes

### Maintenance release

## Contents
**Fixed bugs list**

  Headline
  ----------------------------------------------------------
  [TCPP03] Alignment with new TCPP0203 API namings
  [TCPP03] : Power mode update moved from device to BSP : on VBUSDeinit call, power mode is updated to Low power in case of SRC, or hibernate in case of SNK
  Remove temporary patch which impacts VBUS start (VBUS started too late on Ellisys, TD4.5.1)
  MCUAstyle + Codespell corrections
  Issue in configuration _DRP and _SRC
  U5 Device configuration template update
  Correct Keil compilation warning in usbpd_hw_if_it.c
  Protection for not taking FRS signal into account during PRS sequence
  Implementation of OCP recovery procedure in case of recoverable errors

## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Development Toolchains and Compilers


- IAR Embedded Workbench for ARM (EWARM) toolchain V8.50.6
- RealView Microcontroller Development Kit (MDK-ARM) toolchain V5.32
- STM32CubeIDE v1.7.0

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v3.3.0

</div>


<label for="collapse-section3" aria-hidden="true">v2.0.0 / 26-Nov-2020</label>
<div>

## Main Changes

### Maintenance release

## Contents
**Fixed bugs list**

  Headline
  ----------------------------------------------------------
  Ticket 96061 - Tests TD4.3.x failed on Lecroy with NO_PD Sink version
  [FRS] confirm the FRS event by checking if an Rp resistor is still present
  Ticket 96223 Avoid double definition with LE16 & LE32 macros used in usbh.def
  Codespell corrections
  U5 Device configuration template update


## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Development Toolchains and Compilers


- IAR Embedded Workbench for ARM (EWARM) toolchain V8.32.3
- RealView Microcontroller Development Kit (MDK-ARM) toolchain V5.27
- STM32CubeIDE v1.4.0

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v3.3.0

</div>


<label for="collapse-section2" aria-hidden="true">v1.1.0 / 27-Oct-2020</label>
<div>

## Main Changes

### Maintenance release

## Contents
**Fixed bugs list**

  Headline
  ----------------------------------------------------------
  [DEVICES][U5] : Add TCPP0203 support in U5 device (use of a dedicated GENERATOR define in xml)
  [USBPD][DEVICES][U5] : Merge part of U5 Device into reference code
  [USBPD][DEVICES][U5] : Update GPDMA API used in USBPD Device for U5
  [USBPD][U5] Put CC line in analog mode + Update on the DMA enable


## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Development Toolchains and Compilers


- IAR Embedded Workbench for ARM (EWARM) toolchain V8.32.3
- RealView Microcontroller Development Kit (MDK-ARM) toolchain V5.26
- STM32CubeIDE v1.4.0

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v3.2.0

</div>


<label for="collapse-section1" aria-hidden="true">v1.0.0 / 11-Jun-2020</label>
<div>

## Main Changes

### Initial release

  Headline
  ----------------------------------------------------------
  First official version for STM32U5xx device (source code available)


## Known Limitations

  Outstanding bugs list : None

  Requirements not met or planned in a forthcoming release : None

## Development Toolchains and Compilers


- IAR Embedded Workbench for ARM (EWARM) toolchain V8.32.3
- RealView Microcontroller Development Kit (MDK-ARM) toolchain V5.26
- STM32CubeIDE v1.2.0

## Supported Devices and boards

  All STM32U5xx devices embedding USBPD IP

## Backward compatibility

  No compatibility break with previous version

## Dependencies

 This software release is compatible with USB-C Power Delivery Core Stack Library v3.0.0

</div>



For complete documentation on **STM32 32-bit Arm Cortex MCUs**,
visit: [http://www.st.com/STM32](http://www.st.com/STM32)

This release note uses up to date web standards and, for this reason, should not
be opened with Internet Explorer but preferably with popular browsers such as
Google Chrome, Mozilla Firefox, Opera or Microsoft Edge.