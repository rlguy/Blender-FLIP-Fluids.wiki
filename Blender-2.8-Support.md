_**Current Status:** (June 4th, 2020)_
- _**Fully supported in Blender 2.81 and later, including 2.82, 2.83, 2.9x**_
- _**Also fully supported in Blender 2.79**_
- _Not fully supported in Blender 2.80_

# Blender 2.81+ support

The FLIP Fluids addon is fully supported in Blender versions 2.81 and later. This includes Blender 2.82, 2.83, and 2.9x.

**Important note:** A requirement to prevent render crashes in Blender 2.81+ is to lock the interface during render (**Blender > Render > Lock Interface**). This can also be done automatically by [[activating the Enable Stable Rendering operator in the FLIP Fluid Display panel|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Display-Settings#render-tools]].

# Blender 2.80 support

Blender 2.80 is not fully supported and will never be fully supported due to severe bugs present in Blender 2.80. The Blender developers have fixed these bugs in Blender 2.81. We recommend using FLIP Fluids with Blender 2.81 or higher.

The following topics will detail the known issues in Blender 2.80

## Blender 2.80 Known Issues

The FLIP Fluids addon and simulator will correctly install and run in Blender 2.80, but you may run into issues. These are the current known issues in Blender 2.80.

### Bug: Render Crashes

A bug in Blender 2.80 will cause Cycles/EEVEE crashes for most users. This bug has been reported to the developers here: [T60094](https://developer.blender.org/T60094). This bug has been confirmed and set as a _high priority_. The developers stated that they will fix all high priority bugs before the release of Blender 2.80, but these issues have not yet been fixed.

#### Workarounds
- A possible workaround for this bug is to lock the interface during render (**Blender > Render > Lock Interface**). This workaround does not work for all FLIP Fluids users, unfortunately.
- The best known workaround is to render from the command line. This does not work for all FLIP Fluids users, but has a high rate of success. See this documentation for [[How to Render from the Command Line|Rendering-from-the-Command-Line]].

#### Bug status

Here is a timeline of the progress of this bug:

- **January 3rd** - I reported this bug on the Blender issue tracker [here](https://developer.blender.org/T60094).
- **January 25th** - The bug was confirmed and set to a _**medium priority**_. [Source](https://developer.blender.org/T60094#606702).
- **March 18th** - The bug was raised to _**high priority**_ after multiple reports in commonly used addons (FLIP Fluids and Animation Nodes). [Source](https://developer.blender.org/T60094#642672).
- **April 15th** - According to the [Blender Developer Meeting notes](https://devtalk.blender.org/t/15-april-2019/6481), Blender 2.80 will see a release in July and fixing all bugs listed as high priority is a requirement for release.
- **July 30th** - Blender 2.80 has been released and this bug has not yet been fixed.
- **August 1st** - A Blender developer has responded that this issue can and will be fixed. [Source](https://developer.blender.org/T60094#741710).
- **September 11th** - This issue has been marked as [fixed on the Blender issue tracker](https://developer.blender.org/T60094#773491)! We will focus our time testing and confirming the fix. We will need to make some changes to the addon. [Detailed progress on this task will be posted in this thread](https://github.com/rlguy/Blender-FLIP-Fluids/issues/403#issuecomment-532015575).
- **September 26th** - Full support for Blender 2.81 including crash fixes has been added in experimental FLIP Fluids v9.0.6.1. These fixes will shortly be added to a stable FLIP Fluids release after public testing.
- **October 7th** - After extensive testing, we can confirm the fixes and will include the fixes in the next stable FLIP Fluids release (v1.0.6 available October 10th).
- **October 8th** - FLIP Fluids version 1.0.6 is now available on the Blender Market.

### Bug: Incorrect Alembic export and crashes

A bug in Blender 2.80 will make it not possible to export a FLIP Fluids simulation to Alembic. This bug has been reported to the developers here: [T65816](https://developer.blender.org/T65816) 

A bug in Blender 2.80 may cause crashes when attempting to export a FLIP Fluids simulation to Alembic. This bug has been reported to the developers here: : [T67627](https://developer.blender.org/T67627)

These bugs have been fixed in Blender 2.81 and the fixes are available in the latest stable release of FLIP Fluids.

## Send me a notification when Blender 2.8 issues are fixed!

_**Notice: All issues have been fixed in Blender 2.81. Notifications have been sent out.**_

Don't want to constantly check back on this page to check the status of these issues? We will send you a notification for when all Blender 2.80 issues are fixed and we have confirmed the fixes. How to receive these notifications:
- **I have already purchased the FLIP Fluids product:** ~We will send a notification through the Blender Market email system. You will need to be subscribed to receive notifications from your products. This option is provided at checkout and can be modified in the [Blender Market Privacy Center](https://blendermarket.com/account/privacy-center/consents).~
- **I have not purchased the FLIP Fluids product:** ~Simply send us an email to **_flip.fluids@gmail.com_** requesting that you be notified of these fixes. For example, just send us an email with the subject _Subscribe to Blender 2.80 fixes_~.