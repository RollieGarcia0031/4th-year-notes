---
title: Activity 1 CPE16LAB
tags:
  - cpe16
  - networking
  - "#tools"
  - "#equipments"
  - parts
  - CISCO
---

# Network Hardware Familiarization

## Objectives

Upon completion of this laboratory exercise, the student will be able to

- familiarize with the different networking equipment, cable terminations, common network modules, and tools. Also the student should be able to identify and describe each them.
- identify the purpose of each LED indicator on a Cisco Switch or any Cisco Device
- identify parts, slot and port number of interfaces of a Cisco Router

## Introduction

A network is a group of two or more computers and peripherals connected (wired or wireless) together in order to communicate. For us to fully understand what network is we need to determine and familiarized with the common networking equipment, networking equipment, cable terminations, common network modules, and tools.

## Identifying Networking Equipment

In the following table, insert an image of the networking equipment and give its purpose.

|Networking Equipment|Image|Purpose|
|---|---|---|
|PC|![[1-PC.jpg\|200]]|A general-purpose end device used to run applications and to access network resources and the Internet. It acts as a client that sends and receives data on the network.|
|Switch(Cisco Catalyst 9200)|![[2-switch.jpg\|200]]|A Layer 2 access switch that connects end devices (PCs, IP phones, access points) inside a LAN. It forwards frames based on MAC addresses and supports VLANs and PoE.|
|L3 Switch (Cisco 9300)|![[3-switch-cisco9300.jpg\|200]]|A stackable multilayer switch that switches frames and also routes packets between VLANs at wire speed. Used at the access, distribution or collapsed-core layer.|
|Router ISR|![[4-router-ISR.jpg\|200]]|Integrated Services Router. Connects different networks (LAN to WAN/Internet) by routing packets, and combines routing, security/VPN, voice and WAN services in one box for branch and small/medium sites.|
|Router ASR|![[5-router-ASR.jpg\|200]]|Aggregation Services Router. A high-performance, high-availability router used for WAN aggregation and at enterprise and service-provider edges where large traffic volumes are handled.|
|Wireless Access Point|![[6-wire-access-point.jpg\|200]]|Provides Wi-Fi connectivity to wireless devices and bridges them to the wired LAN. Often managed centrally by a wireless LAN controller.|
|IP Phone|![[7-IP-phone.jpg\|200]]|A telephone that converts voice to IP packets (VoIP) and sends it over the network. Usually powered through PoE from the switch.|
|Server Computer|![[8-server-computer.jpg\|200]]|A powerful computer that provides services and resources to clients, such as web, file, e-mail, DNS, DHCP and database services. Built for continuous operation with redundant power, storage and memory.|
|Firewall|![[9-firewall.jpg\|200]]|A security device that filters traffic between networks (for example inside and outside) based on security rules. It performs stateful inspection, NAT, VPN termination and access control.|
|Ethernet Extender|![[10-ethernet-extender.jpg\|200]]|Extends an Ethernet (and PoE) connection beyond the 100-meter copper limit, using existing UTP, coax or two-wire cabling.|
|IPS/IDS (Intrusion Prevention System/Intrusion Detection System)|![[11-IPS.jpg\|200]]|An IDS monitors network traffic and alerts on suspicious or malicious activity. An IPS sits inline and actively blocks or drops the threat before it reaches the network.|
|Wall Plate|![[12-wall-plate.jpg\|200]]|A faceplate at the work area that holds the jack (RJ-45/RJ-11) where the horizontal cabling ends. A patch cord connects the end device to this outlet.|
|Patch Panel|![[13-pass-panel.jpg\|200]]|A rack-mounted panel that terminates the horizontal copper cabling and provides ports that are cross-connected to switches with patch cords. It keeps cabling organized and easy to change.|
|Fiber Patch Panel|![[14-fiber-patch-panel.jpg\|200]]|A panel that holds fiber adapters and splice trays to terminate, protect and organize fiber optic cables. Fiber patch cords connect it to network equipment.|
|Network Racks|![[15-netowork-racks.jpg\|200]]|Standard 19-inch frames or cabinets that mount and organize switches, routers, patch panels, servers and power units, with cable management and ventilation.|
|Network Pod|![[16-netowork-pod.jpg\|200]]|A self-contained, pre-built modular unit (racks, power, cooling, network, compute and storage) that is deployed as a repeatable building block of a data center or network.|

## Identifying Cable Termination and Cables

In the following table, insert an image of the cable termination and give its purpose.

|Cable Termination|Image|Purpose|
|---|---|---|
|RJ-45|![[17-RJ-45.jpg\|200]]|An 8-position, 8-contact modular connector that terminates twisted-pair Ethernet cable (Cat5e/Cat6) for LAN connections.|
|RJ-11|![[18-RJ-11.jpg\|200]]|A 6-position modular connector (usually 2 or 4 wires used) for telephone lines and DSL connections.|
|Fiber Optic LC termination/cable|![[19-fiberoptic-lc-termination.jpg\|200]]|Lucent/Little Connector. A small form-factor fiber connector with a 1.25 mm ferrule and push-pull latch, used in SFP modules and high-density panels.|
|Fiber Optic SC termination/cable|![[20-fiber-optic-sc-termination.jpg\|200]]|Subscriber/Standard Connector. A square, snap-in (push-pull) fiber connector with a 2.5 mm ferrule, common in patch panels, FTTH and data communications.|
|Fiber Optic ST termination/cable|![[21-fiber-optic-ST-termination.jpg\|200]]|Straight Tip connector. A round fiber connector with a 2.5 mm ferrule and a bayonet twist-lock, mostly used with multimode fiber in older campus networks.|
|Fiber Optic FC termination/cable|![[22-fiber-optic-FC-termination.jpg\|200]]|Ferrule Connector. A threaded, screw-on fiber connector with a metal body and 2.5 mm ferrule, used in test equipment and in high-vibration or telecom environments.|
|MTP/MTO|![[23-mtp-mto.jpg\|200]]|A multi-fiber push-on connector (MPO/MTP) that carries 12 or more fibers in one ferrule. Used for high-density trunks and 40/100/400G parallel optics in data centers.|
|DAC Cable|![[24-DAC-cable.jpg\|200]]|Direct Attach Copper cable. A twinax copper cable with SFP+/QSFP transceivers permanently attached at both ends, used for short, low-cost, low-power links (a few meters) between switches and servers.|
|Smart Serial Cable|![[25-smart-serial-cable.jpg\|200]]|A Cisco cable with a 26-pin smart serial connector on the router end and a DTE/DCE end (V.35, RS-232, etc.). Connects a router serial interface to a CSU/DSU or to another router in a lab.|
|Console Cable|![[26-console-cable.jpg\|200]]|A rollover cable (RJ-45 to DB-9 or USB) that connects a PC to the console port of a router or switch for CLI configuration and management.|
|Cat5e Copper Cable|![[27-cat5e-cable.jpg\|200]]|Unshielded twisted-pair cable rated to 100 MHz that supports up to 1 Gbps over 100 m. Used for horizontal LAN cabling.|
|Plenum Cable|![[28-plenum-rated-cable.jpg\|200]]|Copper cable with a fire-retardant, low-smoke jacket (CMP rating) required in plenum spaces such as air-handling ceilings and ducts.|
|Cat6 Copper Cable|![[29-cat6-coper-cable.jpg\|200]]|Twisted-pair cable rated to 250 MHz that supports 1 Gbps up to 100 m and 10 Gbps up to about 55 m. It has tighter twists and often a separator for less crosstalk.|
|Single Mode Fiber Cable|![[30-fiber-cable-multimode-and-single-mode.jpg\|200]]|Fiber with a very small core (about 9 micrometers) carrying one light path from a laser. Used for long distances (kilometers) such as campus backbones, WAN and telecom links. Usually yellow.|
|Multimode Fiber Cable|![[30-fiber-cable-multimode-and-single-mode.jpg\|200]]|Fiber with a larger core (50 or 62.5 micrometers) carrying multiple light paths from LED/VCSEL sources. Used for short distances (up to a few hundred meters) inside buildings and data centers. Usually orange or aqua.|

## Identifying Network Equipment Modules and Cards

In the following table, insert an image of the network equipment modules and cards then give its purpose.

|Network Equipment Modules|Image|Purpose|
|---|---|---|
|EtherSwitch Service Module Ports|![[31-switch-service-module-port.jpg\|200]]|A module installed in an ISR that adds Layer 2/3 Ethernet switching ports (optionally with PoE), so LAN devices can connect directly to the router chassis.|
|HWIC-16A module|![[32-HWIC.jpg\|200]]|High-Speed WAN Interface Card with 16 asynchronous serial ports. Used to give console/reverse-Telnet access to many devices from one router (terminal server).|
|1000BASE-T SFP|![[33-1000base.jpg\|200]]|A copper SFP transceiver with an RJ-45 port that provides 1 Gbps Ethernet over Cat5e or better cable up to 100 m.|
|1/10/25/50 Base SX SPF|![[34-1-10-25.jpg\|200]]|Short-reach (SX) optical transceivers for multimode fiber (850 nm, LC): SFP (1G), SFP+ (10G), SFP28 (25G) and SFP56 (50G). Used for links within a building or data center.|
|4/40/50/100/400G Base-QSFP|![[35-4_40_50.jpg\|200]]|Quad Small Form-factor Pluggable transceivers that use four lanes to provide 40G, 100G and higher (up to 400G) speeds. Used for high-bandwidth uplinks and data center switching.|
|1600G QSPF-DD|![[36-QSFP.jpg\|200]]|A double-density QSFP form factor with eight electrical lanes, used for the highest speeds (400G/800G up to 1.6T) in data center, cloud and AI networks.|
|Cisco UCS E-Series M6 Server|![[37-UCS-e-series.jpg\|200]]|An x86 blade server module installed in a Cisco ISR service-module slot. It runs applications and virtual machines (compute at the branch) inside the router chassis.|

## Identifying Network Cabling Tools

In the following table, insert an image of the network cabling tools and give its purpose.

|Tools|Image|Purpose|
|---|---|---|
|UTP Wire Stripper|![[38-utp-wire-stripper.jpg\|200]]|Removes the outer jacket of a UTP cable without damaging the inner conductors.|
|UTP Wire Cutter|![[39-wire-cutter.jpg\|200]]|Cuts cable and trims the wire ends evenly before termination.|
|Fiber Splicer|![[40-fiber-splicer.jpg\|200]]|Permanently joins two fiber ends (fusion or mechanical splice) with low signal loss.|
|Crimping Tool|![[41-crimping-tool.jpg\|200]]|Attaches RJ-45/RJ-11 connectors to a cable by pressing the contacts onto the wires.|
|Punch Down Tool / Impact Tool|![[42-punch-down.jpg\|200]]|Pushes wires into the IDC slots of a patch panel, keystone jack or 110 block and trims the excess wire.|
|Velcro Cable Ties|![[43-velcro-cable-tie.jpg\|200]]|Reusable hook-and-loop straps that bundle and organize cables without pinching them.|
|Cable Tester|![[44-cable-tester.jpg\|200]]|Checks continuity and the wire map of a cable, detecting opens, shorts and miswires.|
|Cable Comb|![[45-cable-comb.jpg\|200]]|Holds and aligns the wire pairs in order so they stay straight and untangled when trimming and terminating.|
|Cable Probe and Tone / Cable Identifier|![[46-cable-probe.jpg\|200]]|A tone generator sends a signal on the cable and a probe detects it at the other end, so a specific cable can be traced and identified.|

### Identify the parts of a Catalyst 2960 Switch LEDs

On the table below write the parts of the Switch LED

![[47-Catalyst-2960-Switch-LEDs.jpg]]

|No.|Part|
|---|---|
|1|System (SYST) LED|
|2|Redundant Power System (RPS) LED|
|3|Port Status (STAT) LED|
|4|Port Duplex (DUPLX) LED|
|5|Port Speed (SPEED) LED|
|6|Power over Ethernet (PoE) LED|
|7|Mode button|
|8|Port LEDs|

### Identify Switch LEDs meaning

System LED

|Color|Status|
|---|---|
|Off|System is not powered on.|
|Green|System is operating normally.|
|Amber|System is receiving power but is not functioning properly.|

Redundant Power System LED

|Color|Status|
|---|---|
|Off|RPS is off or not properly connected.|
|Green|RPS is connected and ready to provide backup power if needed.|
|Blinking Green|RPS is connected but unavailable because it is providing power to another device.|
|Amber|RPS is in standby mode or in a fault condition.|
|Blinking Amber|The internal power supply has failed and the RPS is providing power to the switch.|

PoE mode LED

|Color|Status|
|---|---|
|Off|PoE mode is not selected. No PoE port has been denied power or is in a fault condition.|
|Green|PoE mode is selected and the port LEDs show the PoE status of each port.|
|Amber|PoE mode is not selected, and at least one PoE port has been denied power or has a PoE fault.|

### Identify the parts of a Catalyst 2960G-48TC-L Switch Front Panel

On the table below write the parts of the switch

![[48-2960G-48TC-L-Switch-Front-Panel.jpg|533]]

|No.|Part|
|---|---|
|1|10/100/1000 Ethernet ports (48 ports)|
|2|Dual-purpose uplink ports (4 ports, 10/100/1000 copper or SFP)|

### Identify the parts of the Rear Panel of a Cisco 4461 ISR

On the table below write the parts of the router

![[49-Rear-Panel-of-a-Cisco-4461-ISR.jpg]]

|No.|Part|
|---|---|
|1|Status LEDs|
|2|Auxiliary (AUX) port, RJ-45|
|3|RJ-45 Gigabit Ethernet port GE 0/0/0|
|4|SFP Gigabit Ethernet port GE 0/0/0|
|5|RJ-45 Gigabit Ethernet port GE 0/0/2|
|6|SFP+ 10 Gigabit Ethernet port TE 0/0/4|
|7|NIM slot 1|
|8|NIM slot 2|
|9|NIM slot 3|
|10|Ground connection|
|11|Router label tray (serial number/PID)|
|12|SM-X slots 2 and 3 (double-wide service module slot)|
|13|SM-X slot 1|
|14|SFP+ 10 Gigabit Ethernet port TE 0/0/5|
|15|RJ-45 Gigabit Ethernet port GE 0/0/3|
|16|SFP Gigabit Ethernet port GE 0/0/1|
|17|RJ-45 Gigabit Ethernet port GE 0/0/1|
|18|Console port, RJ-45|
|19|USB console port (mini-USB Type B)|
|20|USB Type A port|

### Identifying slot and port number of interfaces on a Cisco 2851 Router

On the image below write the slot or port number of each interfaces

![[50-Cisco-2851-Router.png]]

**Answers (interface slot/port numbers, Cisco 2851):**

Gi 0/0 and Gi 0/1 – the two on-board Gigabit Ethernet ports (left to right).

T1 0/0/0 and T1 0/0/1 – the two T1 ports of the WIC/VWIC in slot 0.

Se 0/1/0 and Se 0/1/1 – the two serial ports of the WIC in slot 1.

ATM 0/2/0 – the ATM interface of the card in slot 2.

Gi 0/3/0 – the Gigabit Ethernet interface of the card in slot 3.

Voice port 2/0/0 – 2/0/23 – the 24 voice ports of the voice module in slot 2.

Fa 1/0 and Fa 1/1 – first two ports at the left of the EtherSwitch module (slot 1); Fa 1/46 and Fa 1/47 – last two ports at the right (the module’s ports run Fa 1/0 to Fa 1/47).