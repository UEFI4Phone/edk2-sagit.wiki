One of the most painful thing on QUALCOMM platform must be its peripherals/drivers' interdependency. Same as its UEFI DXE drivers. Here is a list as a dependency reference.
# SmemDxe  
Descripton:Driver providing access to the platform's Shared Memory.  
Dependency:N/A  
# DALSys  
Description:Driver providing some basic qualcomm services(DAL System?)  
Dependency:SmemDxe  
# DALTLMM  
Description:Driver providing access to the [Top-Level Mode Multiplexer](https://cn.bing.com/dict/tlmm)  
Dependency:DALSys  
# SPIDxe  
Description:Driver providing access to the SPI bus  
Dependency:DALSys DALTLMM (ArchTimer/QTimer/Clock?)  
# SPMIDxe   
Description:Driver providing access to the System Power Management Interface  
Dependency:N/A (DALSys?)  
# I2CDxe  
Description:Driver providing access to the I2C bus  
Dependency:DALSys DALTLMM (ArchTimer/QTimer/Clock?)  
# HWIODxe  
Description:Driver providing access to various I/Os  
Dependency:DALSys  
# ChipInfoDxe  
Description:Driver providing chipset information    
Dependency:DALSys HWIODxe  
# UsbConfigDxe  
Description:Driver configuring USB controller  
Dependency:ChipInfoDxe  
# UsbDeviceDxe  
Description:Driver provides USBDeviceProtocol  
Dependency:USB function driver  
# UFSDxe  
Description:UFS storage driver  
Dependency:N/A(QTimer?)  
