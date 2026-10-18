# Disclaimer
This is just my own system keeping track of all the things I needed, do your own research.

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

- Connect everything, leave AC disconnected.
- On pylontech, switch on all batteries. Press red SW button on master to tun batteries on. DC bus should now be ~48V.
- Connect to Cerbo in VictronConnect and setup wifi connection.
- Connect to web UI on LAN IP.
- Batteries should show up in Cargo now.
- Update Cerbo firmware.
- Switch on Multiplus (I = on, II = Carger-only).
- ...

# References
- [Victron + Pylontech](https://www.victronenergy.com/live/battery_compatibility:pylontech_phantom#victron_pylontech_up2500_us2000_c_d_us3000_us3000c_us5000_us5000b_uf5000_pelio-l_up5000_phantom-s_force-l1_l2)
- [Cerbo GX Manual](https://www.victronenergy.com/media/pg/Cerbo_GX/en/index-en.html)
- [Multiplus-ii Manual](https://www.victronenergy.com/media/pg/MultiPlus-II_230V/en/index-en.html)
- [Grid meter](https://www.victronenergy.com/media/pg/Energy_Meter_VM-3P75CT_Manual/en/index-en.html)
- [ESS](https://www.victronenergy.com/live/ess:start)
- [VE.CAN cable](https://www.victronenergy.com/live/battery_compatibility:can-bus_bms-cable)
