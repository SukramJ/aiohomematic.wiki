On top the auto generated entities, that should cover nearly every available Homematic device, HAHomematic has the possibility to define custom entities. 
If a device (listed below) is supported by a custom entity, then the auto-generated entities will no longer be visible in Home Assistant (HA). 
Instead, the custom entity will use the required entities to support more complex platforms like cover, climate and lock in HA. 

Additional entities could also be defined to be displayed in HA, e.g., a humidity for climate devices. 
Custom entities will also be used to redefine devices as light instead of a switch, or to be able to enable/disable virtual channels. 

State 17.10.2022

The following items of device types is meant to include wildcards, so a HmIP-PS in the list also includes a HmIP-PSM and HmIP-PSM-2.

### Climate
- ALPHA-IP-RBG
- BC-RT-TRX-CyG
- BC-RT-TRX-CyN
- BC-TC-C-WM
- HM-CC-RT-DN
- HM-CC-TC
- HM-CC-VG-1
- HM-TC-IT-WM-W-EU
- HmIP-BWTH
- HmIP-eTRV,
- HmIP-HEATING
- HmIP-STH
- HmIP-WTH
- HmIPW-STH
- HmIPW-WTH,
- Thermostat AA
- ZEL STG RM FWT

### Cover
- HmIP-BROLL
- HmIP-FROLL
- HmIP-BBL
- HmIP-FBL
- HmIP-HDM
- HmIP-DRBLI4
- HmIPW-DRBL4
- HmIP-MOD-HO
- HmIP-MOD-TM
- HM-LC-Bl1-FM-2
- HM-LC-Bl1-FM
- HM-LC-Bl1-PB-FM
- HM-LC-Bl1-SM-2
- HM-LC-Bl1-SM
- HM-LC-Bl1PBU-FM
- HM-LC-JaX
- HM-LC-Ja1PBU-FM
- ZEL STG RM FEP 230V
- 263 146
- 263 147
- HM-LC-BlX
- HM-Sec-Win
- HMW-LC-Bl1

### Light
- HmIP-BSL
- HmIPW-WRC6
- HmIP-BDT
- HmIP-FDT
- HmIP-PDT
- HMW-LC-Dim1L-DR
- HM-DW-WM
- HSS-DX
- 263 132
- 263 133
- 263 134
- HmIPW-DRD3
- HmIP-DRDI3
- HmIP-SCTH230
- HM-LC-Dim1L-CV-2
- HM-LC-Dim1L-CV
- HM-LC-Dim1L-Pl-2
- HM-LC-Dim1L-Pl-3
- HM-LC-Dim1L-Pl
- HM-LC-Dim1PWM-CV-2
- HM-LC-Dim1PWM-CV
- HM-LC-Dim1T-CV-2
- HM-LC-Dim1T-CV
- HM-LC-Dim1T-DR
- HM-LC-Dim1T-FM-2
- HM-LC-Dim1T-FM-LF
- HM-LC-Dim1T-FM
- HM-LC-Dim1T-Pl-2
- HM-LC-Dim1T-Pl-3
- HM-LC-Dim1T-Pl
- HM-LC-Dim1TPBU-FM-2
- HM-LC-Dim1TPBU-FM
- HM-LC-Dim2L-CV
- HM-LC-Dim2L-SM-2
- HM-LC-Dim2L-SM
- HM-LC-Dim2T-SM-2
- HM-LC-Dim2T-SM
- HM-LC-DW-WM
- HM-LC-RGBW-WM
- OLIGO.smart.iq.HM

### Lock
- HmIP-DLD
- HM-Sec-Key

### Siren
- HmIP-ASIR

### Switch
- ELV-SH-BS2
- HmIP-BS2
- HmIP-BSM
- HmIP-FSM
- HmIP-FSI
- HmIP-PS
- HmIP-BSL
- HmIP-DRSI1
- HmIP-DRSI4
- HmIPW-DRS
- HmIP-MOD-OC8
- HmIP-PCBS
- HmIP-PCBS2
- HmIP-PCBS-BAT
- HmIP-SCTH230
- HmIP-USBSM
- HmIP-WGC
- HmIP-WHS2
- HmIPW-FIO6
