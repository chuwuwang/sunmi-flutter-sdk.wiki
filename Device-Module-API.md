🚀 🚀 🚀  **2024.06.07 update**

Operate basic functions of the device, such as obtaining SN, version, buzzer, LED, power, etc.

### 1. getSystemParameters()
Get information about the device, read the properties of the system resource key through the user parameter keyword.
- Parameter
    - String, device related parameter name. Refer to **device_info_constant.dart** 
- Return 
    - String, value corresponding to the parameter.

### 2. enableScreenMonopoly()
Enable screen monopoly mean screen exclusive, power key disabled, volume key disabled, system status bar disabled and system navigation bar disabled. 

Setting up screen exclusivity usually needs an appropriate time to cancel. It is recommended that the user use this interface with the power management lock to keep the screen always bright and unlocked. Otherwise, the screen exclusivity can be maintained after the information screen appears. Only by unplugging the battery and restarting the device can the screen exclusivity be removed.
- Parameter
    - None
- Return    
    - None

### 3. disableScreenMonopoly()
Cancel screen monopoly.
- Parameter
    - None
- Return    
    - None

### 4. enableStatusBarDropDown()
Allow status bar drop down.
- Parameter
    - None
- Return    
    - None    

### 5. disableStatusBarDropDown()
Disable status bar drop down.
- Parameter
    - None
- Return    
    - None

### 6. showNavigationBar()
Show navigation bar.
- Parameter
    - None
- Return    
    - None

### 7. hideNavigationBar()
Hide navigation bar.
- Parameter
    - None
- Return    
    - None

### 8. hideNavigationBarItemKey()
Hide navigation bar items.
- Parameter
    - Int, the keys corresponding to the three buttons of the navigation bar that need to be hidden. Refer to **device_info_constant.dart** 

      static const int navigationBarItemKeyBack = 4194304;

      static const int navigationBarItemKeyHome = 2097152;

      static const int navigationBarItemKeyRecent = 16777216;
- Return    
    - None

### 9. buzzer()
Control the buzzer on the device.
- Parameter
    - Int, beep times (0~100)
    - Int, duration time (unit: ms)
- Return    
    - None
