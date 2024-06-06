## Devices Mudule API

### 1. getSystemParameters()
Get information about the device.
- Parameter
    - String, device related parameter name
        - deviceCode
        - deviceModel
        - deviceBrand
        - serialNumber
        - systemVersionName
        - systemVersionCode
        - debugMode
        - PN
        - terminalUniqueSerialNumber
        - firmwareVersion
        - hardwareVersion
        - reserved
- Return
    - String, value corresponding to the parameter.

### 2. enableScreenMonopoly()
Enable screen monopoly mean screen exclusive, power key disabled, volume key disabled, system status bar disabled and system navigation bar disabled. 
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
Hide navigation bar.
- Parameter
    - Int, the keys corresponding to the three buttons of the navigation bar that need to be hidden. 

      static const int navigationBarItemKeyBack = 4194304;

      static const int navigationBarItemKeyHome = 2097152;

      static const int navigationBarItemKeyRecent = 16777216;

      Please refer to DeviceInfoConstant.drat

- Return    
    - None

### 9. buzzer()
Hide navigation bar.
- Parameter
    - String, device related parameter name
- Return    
    - None
