# COS10025 Technology in an Indigenous Context

**Author:** Tousif Akhand, ICT Student – Software Technology, Swinburne University of Technology Sarawak

My individual reflection report on **HazeTrace**, an AI-based haze source identification system for Sarawak and the recommended design of our group project (group GT05_3, six members).

## Reflection report

**[Read the full report (PDF)](report/COS10025-Reflection-Report-Tousif-Akhand.pdf)**

The report has three parts:

- **Part A – Recommended design:** the haze problem in Sarawak, the problem statement and the improved HazeTrace design, including how the AI detects haze and traces its source, the Indigenous knowledge behind the design and its limitations.
- **Part B – Project reflection:** what worked and what did not in our teamwork, my work in each of the four project phases and my contribution to the group.
- **Part C – Unit learning outcomes:** a reflection on the six learning outcomes using the STAR structure.

> This public copy leaves out the university cover sheet, my student details, the score table for each member's design and the appendix evidence that shows other people (group chats, meeting minutes and the NREB questionnaire). There is no code because HazeTrace is a design concept, so the language bar on GitHub shows only Markdown.

---

## The design concept

HazeTrace is a proposed AI-based haze source identification system. Solar-powered ESP32 sensor nodes measure PM2.5 (PMS5003), carbon monoxide (ZE07-CO), wind speed and direction (anemometer and wind vane) and temperature, humidity and pressure (BME280). The nodes send readings over LoRa to a village gateway, which forwards them over 4G to a cloud server.

On the server, the readings are combined with NASA FIRMS fire hotspots and Himawari satellite data. To begin with, faulty readings are removed and PM2.5 is corrected for humidity. An LSTM autoencoder then learns each node's normal daily pattern and flags a haze event when new readings differ sharply from it. Furthermore, a NOAA HYSPLIT 72-hour back-trajectory traces where the polluted air came from. Only hotspots inside this upwind cone are kept and a Random Forest ranks them by distance, wind alignment, peat cover and the ratio of CO to PM2.5. Finally, a drone checks the top-ranked source and each confirmed case is used to retrain the model.

HazeTrace was my individual design idea. The group chose it from our proposed concepts with an average score of 8.83 out of 10, the highest in the group.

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

To begin with, HazeTrace itself was my individual design, which I presented first among the design ideas in our final presentation. Furthermore, I prepared the Canva and Microsoft templates the group used for its workshop activities, problem statement and design ideas; three of them are in the report's appendix.

## What I learned

To begin with, the project showed me that technology for a community has to fit the people using it, which is why the alerts use local languages and the longhouse head is part of the e-waste plan. Furthermore, it taught me to plan for power, signal range and maintenance in remote areas, not only for the software. Moreover, working in a six-person group taught me how much shared templates help a team keep its documents consistent.

## Limitations of the design

- Low-cost PM2.5 sensors read high in humid air, so the nodes would need calibration.
- The PMS5003 only measures up to 500 µg/m³, which severe haze can exceed.
- Heavy rain and dense forest can weaken the LoRa signal.
- HYSPLIT relies on modelled wind data, so its back-trajectories are estimates.
- HazeTrace was not built or tested; it remains a design concept.
