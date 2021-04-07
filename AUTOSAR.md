**AUTomotive Open System ARchitecture (AUTOSAR)** is a global development partnership of automotive interested parties founded in 2003. It pursues the objective to create and establish an **open and standardized software architecture** for automotive electronic control units (ECUs). Goals include the **scalability** to different vehicle and platform variants, **transferability** of software, the consideration of availability and safety requirements, a **collaboration** between various partners, sustainable use of natural resources, and maintainability during the whole product lifecycle.

## 1. AUTOSAR Communication Stack [[READ](https://www.embitel.com/blog/embedded-blog/what-is-autosar-communication-stack-comstack)]
|Module | Module Short Description | Layer               |Link to Good Articles & Papers|
|-------|--------------------------|---------------------|------------------------------|
| Com   | AUTOSAR COM              |Services Layer       |                              |
| PduR  | PDU Router               |Services layer       |                              |
| CanSM | CAN State Manager        |Services Layer       |                              |
| Cannm | CAN Network Manager      |Services Layer       |                              |
| CanTp | CAN Transport Protocol   |Services Layer       |                              |
| CanIf | CAN Interface            |ECU Abstraction Layer|                              |
|       |CAN Transceiver Driver    |ECU Abstraction Layer|                              |
| Can   | CAN Driver               |MCAL Layer           |                              |

|Module | Related Articles | 
|-------|-----------|
|**ECUM** | [ECU Manager Module](https://sandeeptiwari.com/ecu-manager-module-autosar-ecum/)|
|**BSWM** | [Basic Software Mode Manager Module](https://sandeeptiwari.com/basic-software-mode-manager-autosar-bswm/)|

## 99. Misc..
* [Post Build Guide](http://dev.arccore.com/public/user-doc/UD441x/Post-Build-Guide_25395379.html) by ARC Core