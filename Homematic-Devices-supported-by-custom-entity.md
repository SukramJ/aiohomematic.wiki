On top the auto generated entities, that should cover nearly every available Homematic device, HAHomematic has the possibility to define custom entities. 
If a device (listed below) is supported by a custom entity, then the auto-generated entities will no longer be visible in Home Assistant (HA). 
Instead, the custom entity will use the required entities to support more complex platforms like cover, climate and lock in HA. 

Additional entities could also be defined to be displayed in HA, e.g., a humidity for climate devices. 
Custom entities will also be used to redefine devices as light instead of a switch, or to be able to enable/disable virtual channels. 

State 23.12.2021

## Climate
- BC-RT-TRX-CyG*
- BC-RT-TRX-CyN*
- BC-TC-C-WM*
- HM-CC-RT-DN*
- HM-CC-TC
- HM-CC-VG-1
- HM-TC-IT-WM-W-EU
- HmIP-BWTH*
- HmIP-eTRV*
- HmIP-HEATING
- HmIP-STH*
- HmIP-WTH*
- HmIPW-STH*
- HmIPW-WTH*
- Thermostat AA*
- ZEL STG RM FWT

## Cover
- HmIP-BROLL
- HmIP-FROLL
- HmIP-BBL
- HmIP-FBL
- HmIP-HDM1
- HmIP-DRBLI4
- HmIPW-DRBL4
- HmIP-MOD-HO
- HmIP-MOD-TM
- HM-LC-Bl1*
- HM-LC-Ja1PBU-FM
- ZEL STG RM FEP 230V
- 263 146
- 263 147
- HM-LC-BlX
- HM-Sec-Win
- HMW-LC-Bl1*

## Light
- HmIP-BSL (colored lights)
- HmIP-BDT
- HmIP-FDT
- HmIP-PDT*
- HM-LC-Dim1*
- HM-LC-Dim2*
- HMW-LC-Dim1*
- HM-DW-WM
- HSS-DX
- 263 132
- 263 133
- 263 134
- HmIPW-DRD3
- HmIP-DRDI3

## Lock
- HmIP-DLD
- HM-Sec-Key*

## Switch
- HmIP-BSM
- HmIP-FSM*
- HmIP-FSI*
- HmIP-PS*
- HmIP-BSL
- HmIP-DRSI1
- HmIP-DRSI4
- HmIPW-DRS*
- HmIP-MOD-OC8
- HmIP-PCBS
- HmIP-PCBS2
- HmIP-PCBS-BAT
- HmIP-USBSM

## No support
- HmIP-MIO16-PCB : Too much functionality. Device is better supported without custom entities.
- HmIP-MIOB : Too much functionality. Device is better supported without custom entities.
