# _This feature is no longer present due to the steam release!_

***

***


This feature makes it possible to change the installation directory where Dreadnought is located according to windows. This will solve the following issues:
 - Unable to properly uninstall the client
 - The support tool being unable to initially locate the client

## How does this feature work?

#### Step 1
This feature requires you to start the `support-tool.exe` as administrator to allow the tool to tell windows where it's installed. 

![Run as administrator](https://i.imgur.com/TwopZ7F.png)

> _Note that this is currently the only feature that requires administrator permissions to be executed and it's recommended to start the tool without doing so in the majority of cases._

***

#### Step 2
In the top left menu select 'Tools' and then 'Change Installation Directory'.

![Change Installation Directory](https://i.imgur.com/hzZxjGT.png)

***

#### Step 3-A
The popup window has an input field which should show either nothing, or a predetermined path ending with `DreadnoughtLauncher.exe`.

In case the field has been filled in for you, there are 2 possibilities:
 - You have a Desktop shortcut which refers to the Dreadnought launcher
 - This is the location where windows thinks it is and the tool has found this to be true

If so, verify if the location filled in is correct and press 'Save Changes' when done. Is not the case or is the input empty? Go to **Step 3-B**. 

![Popup](https://i.imgur.com/N2uft9n.png)

***

#### Step 3-B

In case the field is empty or the location was incorrect, this means that the tool was unable to verify where Dreadnought was installed. Click on the 'Select Installation' button and find your `DreadnoughtLauncher.exe`. Once done, verify if the location filled in is correct and press 'Save Changes' when done.

