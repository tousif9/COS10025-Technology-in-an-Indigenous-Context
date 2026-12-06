# COS10025 Technology in an Indigenous Context

**Author:** Tousif Akhand, ICT Student – Software Technology, Swinburne University of Technology Sarawak

A summary of **HazeTrace**, a design concept from our group project (group GT05_3, six members) for finding the source of haze near rural longhouse communities in Sarawak.

> This repository describes a design concept only. There is no code, and the group report is not published here because it includes the work of other members.

---

## The design concept

HazeTrace is a proposed AI-based haze source identification system. Solar-powered ESP32 sensor nodes measure PM2.5 (PMS5003), carbon monoxide (ZE07-CO), wind speed and direction (anemometer and wind vane) and temperature, humidity and pressure (BME280). The nodes send readings over LoRa to a village gateway, which forwards them over 4G to a cloud server.

On the server, the readings are combined with NASA FIRMS fire hotspots and Himawari satellite data. To begin with, a simple threshold flags unusual readings; furthermore, an LSTM autoencoder looks for anomalies the threshold misses. A NOAA HYSPLIT 72-hour back-trajectory then traces where the polluted air came from, and the nearby hotspots are ranked using wind direction, peatland data and the ratio of CO to PM2.5.

The group chose HazeTrace from our proposed concepts with an average score of 8.83 out of 10.

## Improvements proposed for the community

- A coloured beacon and siren, plus SMS alerts in Iban, Bidayuh and Malay
- Alert levels based on the Malaysian Ambient Air Quality Standard (35 µg/m³ for PM2.5) and LoRa settings that follow MCMC rules
- An e-waste take-back plan in which old nodes are returned through the tuai rumah (longhouse head) to Department of Environment centres
- Peat moisture and groundwater sensors for early warning of peat fires
- Community smoke reports sent by SMS or a push button
- A solar LoRa repeater for longhouses far from the gateway

## Cost and power

Each node was estimated at about RM 650 to RM 1,210. A 10 W solar panel with a 12.8 V LiFePO₄ battery was estimated to give about 14 days of operation.

## My contribution

I prepared the Canva and Microsoft templates the group used for its documents and presentation.

## What I learned

To begin with, the project showed me that technology for a community has to fit the people using it, which is why the alerts use local languages and the longhouse head is part of the e-waste plan. Furthermore, it taught me to plan for power, signal range and maintenance in remote areas, not only for the software. Moreover, working in a six-person group taught me how much shared templates help a team keep its documents consistent.

## Limitations of the design

- Low-cost PM2.5 sensors read high in humid air, so the nodes would need calibration.
- The PMS5003 only measures up to 500 µg/m³, which severe haze can exceed.
- Heavy rain and dense forest can weaken the LoRa signal.
- HYSPLIT relies on modelled wind data, so its back-trajectories are estimates.
- HazeTrace was not built or tested; it remains a design concept.
