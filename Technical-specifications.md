Technical specifications are key to determining the impact of a technology on the electricity or gas network. When you include a technology in your LES, it is given default technical parameters that are based on research by Quintel and that are also used in the Energy Transition Model. All research underlying the data used in the ETM is publicly available on the [ETDataset-public repository](https://github.com/quintel/etdataset-public). Within this repository you can find a so called node source analyses for each technology in the ETM. Below the technologies that are relevant for ETMoses are highlighted, including direct links to the related node source analyses.

# P2P battery

Experts from Alliander stated that a battery system with a storage volume of around 10 kWh are currently the norm. We have based the battery in the ETM and ETMoses on a commercial-off the-shelf system is provided supplied by [Wholesale Solar](http://www.wholesalesolar.com/backup/4400-watt-home-battery-backup-system.html), which has a storage volume of 9.6 kWh at a cost of around EUR 6000.-. This system includes all necessary accessories and is basically plug-and-play.

All other specifications can be found in the [P2P node source analysis](https://github.com/quintel/etdataset-public/blob/master/nodes_source_analyses/households/households_flexibility_p2p_electricity.converter.xlsx) on ETDataset-public.

## Electric vehicles

Electric vehicles could provide a large buffer volume for electricity when they are connected to the grid. Since you typically buy your car for a different purpose (i.e. mobility), we do not take any costs into account for using your electric vehicle for buffering electricity. At present, electric vehicles are, however, more expensive that cars with a combustion engine. You can set the expected additional investment costs in your national scenario using the [additional investment costs slider in the ETM](https://pro.energytransitionmodel.com/scenario/costs/transport_costs/investments-electric-cars). These additional investment costs will be take into account in ETMoses.

Electric vehicles come with a wide variety of battery volumes. We have decided to use a battery storage volume of 25 kWh as a representative volume for now. This is however developing quickly. All other parameters can be found in the [the EV node source analysis](https://github.com/quintel/etdataset/blob/master/nodes_source_analyses/transport/transport_car_using_electricity.converter.xlsx)).

As mentioned before, electric vehicles can only be charged or discharged if they are connected to the grid. This behaviour is described by so called load profiled, the details of which can be found in the [[Profiles]] section.

## Heat pumps

The specifications of heat pumps have been researched extensively in the context of the Energy Transition Model. In ETMoses we use the same specifications. Below are the links to the sources of the heat pumps.

- [Heat pump for space heating (air)](https://github.com/quintel/etdataset/blob/master/nodes_source_analyses/households/households_space_heater_heatpump_air_water_electricity.converter.xlsx)
- [Heat pump for space heating (ground)](https://github.com/quintel/etdataset/blob/master/nodes_source_analyses/households/households_space_heater_heatpump_ground_water_electricity.converter.xlsx)
- [Heat pump for hot water (air)](https://github.com/quintel/etdataset/blob/master/nodes_source_analyses/households/households_water_heater_heatpump_air_water_electricity.converter.xlsx)
- [Heat pump for hot water (ground)](https://github.com/quintel/etdataset/blob/master/nodes_source_analyses/households/households_water_heater_heatpump_ground_water_electricity.converter.xlsx)


## P2H

The most feasible way to implement P2H for hot water is to add a small electric boiler (~100 liter) before an existing condensing combi boiler. The water in the electric boiler can be heated with excess (or cheap) electricity, effectively preheating the water that goes into the combi boiler and leaving less heating to be done for the combi boiler. This reduces the gas consumption.

We used [this electric boiler](http://www.elektrischeboiler.eu/lemet-elektrische-boiler/Elektrische-boiler-100-Liter-Horizontaal-Lemet-Greenline) as a representative; this boiler has a electrical capacity of 2 kW at a cost of EUR 210.- In addition to the electric boiler, you also need some control electronics to drive it. We estimate the costs of these electronics at around EUR 50,-. All other specifications can be found in the [node source analysis] (https://github.com/quintel/etdataset-public/blob/master/nodes_source_analyses/households/households_flexibility_p2h_electricity.converter.xlsx).

## P2G

Most of the P2G specifications are based on two good overview studies ([DNV KEMA (2013)](http://www.dnv.com/binaries/dnv%20kema%20%282013%29%20-%20systems%20analyses%20power%20to%20gas%20-%20technology%20review_tcm4-567461.pdf) and [Smolenka (2011)](http://www.now-gmbh.de/fileadmin/user_upload/RE_Publikationen_NEU_2013/Publikationen_NIP/NOW-Studie-Wasserelektrolyse-2011.pdf))

P2G systems come in many different sizes, each having their own specific application. For now, we decided to implement only one size of system. The first decision to make is if we are adding a methanisation step. This only makes sense if there is a source of CO<sub>2</sub> available which in the Netherlands is only the case in industrial areas (e.g. the Maasvlakte and the Eemshaven). For the testing grounds such source might not be available and @ChaelKruip and I decided not to add the methanisation step.

Next, two technologies are commercially available: alkaline electrolysis and Proton Exchange Membrane (PEM) electrolysis. By comparing paragraph 2.2.2 and 2.3.3 of Smolinka (2011), I concluded that PEM systems are more suitable for our application (i.e. converting excess electricity from RES-E peaks into gas) as PEM systems can deal with loads between 0 - 100 % of their peak load, while alkaline systems are limited to 40 - 100 % of their peak load.

Finally we found the [Siemens Silyzer 100](http://www.industry.siemens.com/topics/global/en/pem-electrolyzer/silyzer/silyzer-systems/Pages/silyzer-systeme1105-9496.aspx), a commercially available system that is capable of producing up to 4 kg of H<sub>2</sub> per hour (i.e. 45 Nm<sup>3</sup> / hour). This system is quite close to Scenario A in Table 5-3 from Smolinka (2011) and I think this is good source for the attributes of the P2G technology in the ETM. I will verify these numbers with Siemens.

- input_capacity = 135 kW (calculated as 30 Nm<sup>3</sup> * 4.5 kWh / Nm<sup>3</sup>)
- conversion_efficiency = 4.5 kWh / Nm<sup>3</sup>)
- calorific_value_hydrogen = 3.54 kWh / Nm<sup>3</sup> (HHV)
- initial_investment = 323180 EUR (Table 5-3 and input_capacity)
- cost_of_installing = 32318 EUR (Table 5-3)
- technical_lifetime = 15 years (from Table 5-2, 10-20 years)
- availability = 0.91 (from DNV KEMA (2013)

(All tables mentioned are from Smolinka (2011).)

The conversion_efficiency of the system changes significantly with the produced H<sub>2</sub> volume (~ 30 %, see Figure 2-4 (Smolinka (2011)). We could consider implementing this relation int the ETM.

The 'cold start' time for such a PEM P2G system is less than 10 minutes. Since this is shorter than the time resolution of the testing grounds calculations, I would suggest to keep the conversion efficiency independent of the time that the P2G system runs.