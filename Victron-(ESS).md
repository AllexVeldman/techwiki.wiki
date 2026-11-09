# Disclaimer
This is just our system keeping track of all the things we needed, don't use this as-is, do your own research.

# System components
- 2x Pylontech US5000
- Victron Multiplus-ii
- Victron Cerbo GX
- Victron EV Charger
- SolarEdge PV Inverter

```mermaid
flowchart TD
    S[SolarEdge]
    M[Multiplus-ii]
    P[Pylontech US5000]
    C[Cerbo GX]
    VRM
    G[Grid]
    F["125A class-T fuse"]
    D[Disconnect]
    EVC[EV Charger]
    Pow[Power Monitor]
    LAN

    VRM---|internet|LAN
    LAN---S
    LAN---Pow
    LAN---C
    LAN---EVC
    
    M-->G
    C-->|"VE.BUS (ethernet)"|M
    C-->|"VE.CAN->CAN bus (Type A)"|P
    S-->G
    M-->D
    D-->F
    F-->P
```

# Configuration
UX is not great here, some parts can be done through VictronConnect, some directly on the Cerbo web interface, some need VEConfigure (which is windows only...)

## Initial setup
- Connect everything, leave AC disconnected.
- On pylontech, switch on all batteries. Press red SW button on master to tun batteries on. DC bus should now be ~48V.
- Connect to Cerbo in VictronConnect and setup wifi connection.
- Connect to Cerbo web UI on LAN IP.
- Batteries should show up in Cerbo device list.
- Update Cerbo firmware.
- Switch on Multiplus (I = on, II = Carger-only).
- Inverter should show up in Cerbo device list
- Connect Cerbo to Victron Remote Management (VRM), allows remote access to connected devices.
- Update firmware of Multiplus, follow instructions in VRM
  - Needs VEConfigure to re-upload the configuration file when done, so get your windows PC here.



## VEConfigure settings (ESS)
To deliver power back to the grid, a grid code needs to be configured together with the ESS Assistant.

After ESS Assistant setup, check the charge settings:
- Battery type: Lithium
- Charge curve: Fixed
- Absorption voltage: 52.0V
- **Float voltage: 51.0V**
- Absorption time: 1 Hr

ESS System settings:
- Battery system: Externally managed LiFePo4
- Sustain voltage: 48V
- Dynamic cut-off values: all values 46V
- Restart offset: 1.2V

## Cerbo GX settings
Battery charge settings will be communicated through the systems using DVCC.

- Settings > System Setup > Charge Control:
  - DVCC: ON
  - Shared Voltage Sense: OFF
  - Shared Temperature Sense: OFF
- Settings > System Setup > ESS:
  - [Mode](https://www.victronenergy.com/media/pg/Energy_Storage_System/en/configuration.html#UUID-9da5aea1-7c3d-d801-4a02-ae9feecf6d0f) - Optimized with BatteryLife: Excess PV used to charge battery, battery powers load when lack of PV.
  - Grid metering: external meter
  - [Limit inverter power](https://www.victronenergy.com/media/pg/Energy_Storage_System/en/configuration.html#UUID-46d07eb6-7e0a-d2f8-20f2-a8b6eed61b1d): limit DC draw, applies to total of all multis connected
- Settings > Devices > Multiplus:
  - [Grid Current Limit](https://www.victronenergy.com/media/pg/Cerbo_GX/en/ve-bus-inverter-charger-monitoring.html#UUID-90a8f1f6-352b-d750-2483-a040c04c8503)

# EV Charger
The EVC connects to the Cerbo over MQTT, no need for a separate broker though the Cerbo runs one.

- On Cerbo: Settings > Integrations > MQTT Devices > Activate
- On EVC: General > GX device
  - Communication: Enabled
  - Type: MQTT
  - Discover > select device > Pair > Save

When configured as an "Opportunity Load" in GX and enableing "auto" mode, the EVC starts charging once there is more excess solar available than the minimum charge current.
Note that the actual excess solar power needed depends on if the EVC is connected 1 or 3 phase.
- In 1 phase, 1x6A (~1400W) is enough to start charging.  
- In 3 phase, 3x6A (~4000W) is needed to start charging.

When disabling opportunity loads, the EVC will internally determine when to start charging based on home battery SoC, which can consume battery power, depending on [Allow Battery/Grid power for Auto mode](https://www.victronenergy.com/media/pg/EV_Charging_Station_NS/en/setup,-configuration---operation.html#UUID-fd32ebd6-5234-bc3c-2658-c2ab07d4855e) and [Allow low excess solar power for auto mode](https://www.victronenergy.com/media/pg/EV_Charging_Station_NS/en/setup,-configuration---operation.html#UUID-fd32ebd6-5234-bc3c-2658-c2ab07d4855e).

So if you want to charge from a smaller solar system, and have the option to charge faster when needed, you need a way to switch between 1 and 3 phase.
There is a [community post](https://community.victronenergy.com/t/charging-an-ev-with-excess-solar-switching-between-1p-and-3p/21181/15) about this setup which I have not tried. [Guide](https://communityarchive.victronenergy.com/storage/attachments/evcs-phasenumschaltung.pdf)

Set the "multiple relay charging" register: `pipx run modbus_cli <IP>:50200 5100=1`.
The port depends on if GX communication is using MQTT or ModBus.

# References
- [Victron + Pylontech](https://www.victronenergy.com/live/battery_compatibility:pylontech_phantom#victron_pylontech_up2500_us2000_c_d_us3000_us3000c_us5000_us5000b_uf5000_pelio-l_up5000_phantom-s_force-l1_l2)
- [Cerbo GX Manual](https://www.victronenergy.com/media/pg/Cerbo_GX/en/index-en.html)
- [Multiplus-ii Manual](https://www.victronenergy.com/media/pg/MultiPlus-II_230V/en/index-en.html)
- [Grid meter](https://www.victronenergy.com/media/pg/Energy_Meter_VM-3P75CT_Manual/en/index-en.html)
- [EVC](https://www.victronenergy.com/media/pg/EV_Charging_Station_NS/en/index-en.html)
- [ESS](https://www.victronenergy.com/live/ess:start)
- [VE.CAN cable](https://www.victronenergy.com/live/battery_compatibility:can-bus_bms-cable)
- [Assistants](https://www.victronenergy.com/live/assistants:start)
- [GX + SolarEdge](https://www.victronenergy.com/live/venus-os:gx_solaredge)
- [Android GX WiFi Display](https://www.victronenergy.com/media/pg/Android_GX_WiFi_Display/en/index-en.html)
- [Assign phase feature](https://community.victronenergy.com/t/feature-request-set-phase-of-mp-ii/37556)
- [EVC ModBus registers](https://www.victronenergy.com/upload/documents/EVCS-Modbus-TCP-register-list-v3.9.xlsx)