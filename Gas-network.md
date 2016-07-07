ETMoses can help to answer the following questions relevant in the discussions about gas-infrastructure:

* When building a new neighbourhood: should we invest in gas infrastructure?
* For existing neighbourhoods: should we refurbish existing infrastructure?
* How big are the investments in the electricity network that we can prevent if we keep the current gas network operational? And what would that cost?
* What is the capacity for feeding locally produced gas (hydrogen, biogas) back into the network? 
* What losses are associated with feeding in upgrading locally produced gas and  to a higher pressure level in the case the capacity or demand in the area is not enough?

In this section we describe how ETMoses takes the following aspects of gas infrastructure into account:

* [Yearly depreciation and maintenance cost of the gas network] (https://github.com/quintel/etmoses/wiki/Gas-network#yearly-depreciation-and-maintenance-cost-of-the-gas-network)
* [Consumption of gas by various stakeholders (including possible costs)] (https://github.com/quintel/etmoses/wiki/Gas-network#consumption-of-gas-by-various-stakeholders-including-possible-costs)
* [Production of gas by various stakeholders (including possible benefits)] (https://github.com/quintel/etmoses/wiki/Gas-network#production-of-gas-by-various-stakeholders-including-possible-benefits)
* [Load on the gas network] (https://github.com/quintel/etmoses/wiki/Gas-network#load-on-the-gas-network)

Before doing so, we will give a short overview of the user interface related to the gas network in ETMoses.

# User interface

When editing a LES, the user is shown the following gas asset list:

![Gas asset list](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_gas_asset_list.png)

The user can select the assets at each pressure level and adjust their properties. The default parameters for these assets are derived from the total national gas assets scaled down to the number of gas connections in the LES. The research behind this is documented in this [spreadsheet](http://refman.energytransitionmodel.com/publications/2038).

The acronyms used in the gas asset table are explained below:

- pe_lp: a gas pipe at 100 mbar made out of PE
- pvc_lp: a gas pipe at 100 mbar made out of PVC
- steel_lp: a gas pipe at 100 mbar made out of steel
These three are the most common used materials at the 100 mbar level. 

- pe_hp: a gas pipe at 4 or 8 bar made out of PE
- ductile_iron_hp: a gas pipe at 4 or 8 bar made out of ductile iron
These together with the steel pipes are the most common used materials for gas pipes at 4 and 8 bar. 

- as: afleverstation = delivery station
- has: hoofd afleverstation = main delivery station
For an explanation see this issue: https://github.com/quintel/etmoses/issues/984 

- drs: drukregelstation = pressure control station
The connector between 8 bar and 4 bar.  

# Yearly depreciation and maintenance cost of the gas network

Similar to the depreciation costs of other technologies and assets, the depreciation costs for gas infrastructure is calculated as:
```
depreciation_costs = initial_investment / technical_lifetime + om_costs_per_year
```
Where the `om_costs_per_year` are the annual fixed operation and maintenance costs. The depreciation costs are added to the [[business cases]] for the stakeholder(s) which own(s) (part of) the gas network. The stakeholder can be chosen per asset in the gas asset list:



The total depreciation costs per stakeholder are shown on the diagonal of the business case matrix:
![Business case matrix: the yearly cash-flows between all stakeholders are shown here. Diagonals show the yearly depreciation costs including fixed operation and maintenance costs.](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_business_case_matrix.png)

NOTE: `technical_lifetime`,  `initial_investment` and `om_costs_per_year` are attributes of the assets and are based on internal research from Alliander. Currently, the user cannot change these attributes in the front-end.



# Consumption of gas by various stakeholders (including possible costs)

In this section we describe how the consumption of gas as a commodity by stakeholders is taken into account. To do this we need to explain how:
* Gas-consumption is associated with a stakeholder
* Gas-consumption is measured
* Gas-consumption is taken into account in market models and business cases

## Associating gas-consumption with stakeholders
Consumption can take place at the lowest (125 millibar) pressure level of the gas network. An end-point of the electricity network topology is 'connected' to the gas network *if there is at least one gas-technology attached to that end-point*.

The number of gas-connections is determined similarly to the number of connection for the electricity network: the number of base-load technologies is used as a proxy. 

## Measuring gas-consumption
The user can add transactions in the Market Model based on gas-consumption by adding a new line and selecting gas-consumption as a measure:
![Gas consumption in the Market Model](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_gas_consumption_transaction.png)

The gas consumption is measured for all the end-nodes in the electricity topology which are also gas-connections (see previous section) which belong to the stakeholder which is selected under "measured at stakeholder".

## Associating financial transactions to gas-consumption
Gas-consumption transactions between stakeholders can be based on the following tariffs:
* Fixed price
* Price profile
* Merit-order price (note that this is the electricity Merit-Order price!)

# Production of gas by various stakeholders (including possible benefits)

Local production of gas can be fed into the network at the lowest (125 millibar) level by using a power-to-gas (P2G) installation. 

Similar to the consumption of gas, production of gas (by any stakeholder associated with an end-point of the topology where gas is fed into the network) can be used in market model transactions. 

Gas-production transactions between stakeholders can be based on the following tariffs:
* Fixed price
* Price profile
* Merit-order price (note that this is the electricity Merit-Order price!)

# Load on the gas network

In this section we detail how the flow of gas impacts the load on the gas infrastructure. 

## Modelling

### Topology
The topology of the gas-network is very much circular/meshed: 
![et-moses__voorbereiding_sparringsessie_ontwikkeling_gasinfra_-_chael_kruip_quintel_com_-_quintel_intelligence_mail](https://cloud.githubusercontent.com/assets/1303760/13667067/0bfba1b0-e6b5-11e5-8f8d-08b131a2ba1f.png)

Many routes can be taken from one point in the network to another. This suggests the following simplifying assumption: we describe the gas network primarily by its different pressure-levels. 

### Consumption and production
At the lowest level, gas can be extracted or fed into the network. Higher levels accommodate the flow subject to possible constraints related to the connections between the levels.

### Storage of gas
In practice the potential for 'passive buffering', that is storing gas in the pipes of a pressure level without using compression is negligible compared to the potential for 'dynamic buffering' which uses compression.
ETMoses therefore compresses locally fed-in gas using compressors to move upward from the lowest to the highest level unless the gas is consumed again at an intermediate level.

## Calculator: flow trough levels

In order to calculate the potential for storing gas and the losses associated with feeding-in of locally produced gas, the following attributes have to be known for each pressure level:

* capacity for extraction (consumption) [kW]: The capacity of extraction is assumed to be unlimited
* capacity for feed-in [kW]: The capacity for feed-in is limited by the installed capacity of compressors
* losses for compression of feed-in [kW] due to capacity or demand contraints at the lower level: Losses are taken to be 3% per compression-step

Contrary to the load calculation for electricity, there is no flexible network topology but rather a static 'stack' of buffers which communicate with each other. The gas topology can be visualised as follows:

![20141209_topology_interface_v1_key](https://github.com/quintel/etmoses/blob/master/documentation/images/20160705_gas_flow_levels.png)

The levels, and the connectors have the same structure and functionality at all levels. The attributes included in the above image are variable and are directly determined by the choices the user makes in the [asset page](https://github.com/quintel/etmoses/issues/850#issuecomment-196768311).

## Calculation steps

The calculation steps are (for each time-step):

1. start at lowest gas level and add/subtract all load of connected gas-technologies.
2. check sign of load
  * if net consumption, import from higher level and go to step 5, 
  * if net production, pressurise gas constrained by compressor capacity and subtract losses
4. keep track of the size of the flow and the losses and store them
5. go to the next level

## Visualisation
Load on the gas network can be viewed at 15 minute values and as yearly totals. More details can be found in the [[loads and flows]] section.

# APPENDIX

# Average cost of gas connections for households

## Specified per individual household
* capacitiy tariff (investments & operational cost in gasnetwork + meteringcost + transportcost of gas)

Capacity tariffs 2015 for 'kleinverbruikers'

Connection type	| Tarief in € per dag incl. btw	| Tarief in € per dag excl. btw | Tarief in € per jaar incl. btw	| Tarief in € per jaar exc. btw |
--------------- | ----------------------------- | ----------------------------- | ------------------------------ | ----------------------------- |
No metering	| 0,2487| 0,2056 | 90,8032 | 75,0440 |
t/m 10 m3/h (annual useage less than 500 Nm3/year) | 0,3166 | 0,2617 | 115,5798 | 95,5205 |
t/m 10 m3/h (annual useage between 500 t/m 4000 m3/year) | 0,4403 | 0,3639	| 160,7164 | 132,8235 |
t/m 10 m3/h (annual useage more than 4000 m3/year) | 0,6875 | 0,5682 | 250,9455 | 207,3930 |
More than 10 m3/h and 16 m3/h | 1,1792 | 0,9746 | 430,432  | 355,7290 |
More than 16 m3/h and 25 m3/h	| 1,6785 | 1,3872 | 612,6568 | 506,3280 |
More than 25 m3/h and 40 m3/h	| 2,9324 | 2,4235 | 1.070,3387 | 884,5775 |
More than 25 m3/h and 40 m3/h + EVHI| 4,6108 | 3,8106 | 1.682,9514 | 1.390,8690 |

 - connection cost (investment in new connection)

Tarieven 2015 nieuwe gasaansluiting voor kleinverbruikers, inclusief maximaal 25 meter aansluitleiding.

Gasmetering installation | Capacity in Nm3/h | Tariff in € incl. VAT. |	Tariff in € excl. VAT.  |
------------------------ | ----------------- | ---------------------- | ----------------------- |
G41 | Max.  6 | 895,40 | 740,00 |
G61 | Max.  10 | 895,40 | 740,00 |
G102 | More than 10 t/m 16 | 1.821,05 | 1.505,00 |
G162 | More than 16 t/m 25 | 1.821,05 | 1.505,00 |
G252 | More than 25 t/m 40 | 2.651,11 | 2.191,00 |

 - decommissioning cost (cost to remove old connection)
Tarieven 2015 verwijdering gasaansluiting voor kleinverbruikers	

Decomissioning category | (standard connection, construction area connection and temporary connection) | Tariff in € incl. VAT | Tariff in € excl.VAT |
----------------------- | ---------------------------------------------------------------------------- | --------------------- | -------------------- |
Normal decomissioning time t/m G25 (done within 10 working days) | free*	| free* |
Short decommisioning time t/m G25 (between 1 and 10 working days) | 431,97 | 357,00 |
Urgent decommissiongin t/m G25 (at the same day_ | 603,79 | 499,00 |
already demolished, if there is damage | customized | customized |

----------------------------------------------------------------------------------------------------------------------
## Not specified for individual household

 - refurbising of old gaspipes
