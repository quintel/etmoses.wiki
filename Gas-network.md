ETMoses can help to answer the following questions relevant in the discussions about gas-infrastructure:

* When building a new neighbourhood: should we invest in gas infrastructure?
* For existing neighbourhoods: should we refurbish existing infrastructure?
* How big are the investments in the electricity network that we can prevent if we keep the current gas network operational? And what would that cost?
* What is the capacity for feeding locally produced gas (hydrogen, biogas) back into the network? 
* What losses are associated with feeding in locally produced gas?

In this section we describe how ETMoses takes the following aspects of gas infrastructure into account:

* Yearly depreciation and maintenance cost of the gas network
* Consumption of gas by various stakeholders (including possible costs)
* Production of gas by various stakeholders (including possible benefits)
* Load on the gas network
* Possible constraints on the gas network regarding feed-in of locally produced gas

# Yearly depreciation and maintenance cost of the gas network

Similar to the depreciation costs of other technologies and assets, the depreciation costs for gas infrastructure is calculated as:
```
depreciation_costs = initial_investment / technical_lifetime + om_costs_per_year
```
Where the `om_costs_per_year` are the annual fixed operation and maintenance costs. The depreciation costs are added to the [[business cases]] for the stakeholder(s) which own(s) (part of) the gas network. The stakeholder can be chosen per asset in the gas asset list:
![Gas asset list](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_gas_asset_list.png)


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

The gas consumption is measured for all the end-nodes in the electricity topology which are also gas-connections (see [[Associating gas-consumption with stakeholders]]) which belong to the stakeholder which is selected under "measured at stakeholder".

## Associating financial transactions to gas-consumption
Gas-consumption transactions between stakeholders can be based on the following tariffs:
* Fixed price
* Price profile
* Merit-order price (note that this is the electricity Merit-Order price!)

# Production of gas by various stakeholders (including possible benefits)

Local production of gas can be fed into the network at the lowest (125 millibar) level by using a power-to-gas (P2G) installation or a generic gas producing technology.

# Load on the gas network
# Possible constraints on the gas network regarding feed-in of locally produced gas


# APPENDIX

# Levels rather than topology

The gas-network is very much circular/meshed (vermaasd): 
![et-moses__voorbereiding_sparringsessie_ontwikkeling_gasinfra_-_chael_kruip_quintel_com_-_quintel_intelligence_mail](https://cloud.githubusercontent.com/assets/1303760/13667067/0bfba1b0-e6b5-11e5-8f8d-08b131a2ba1f.png)

Many routes can be taken from one point in the network to another. This suggests the following simplification: we describe the gas network primarily by its different pressure-levels. Consumers/producers can be connected at different levels.

# Calculator: flow trough levels

In order to calculate the potential for storing gas and the losses associated with feeding-in of locally produced gas, the following attributes have to be known for each pressure level:

* storage volume [kWh or, equivalently, m^3]
* capacity for extraction (consumption) [kW]
* capacity for feed-in [kW]
* losses for for feed-in [kW] due to need for compression

In order to calculate effects of asset management choices, the following attributes may be relevant:

* investment cost of relevant types of pipes [EUR/m]
* removal cost of relevant types of pipes [EUR/m]
* refurbishing cost of relevant types of pipes [EUR/m]
* cost of GOS [EUR/kW]
* variable O&M cost for GOS [EUR/kWh]
* cost of DSR [EUR/kW]
* variable O&M cost for DSR [EUR/kWh]
* cost of "Overslag station" [EUR/kW]
* variable O&M cost for "Overslag station" [EUR/kWh]
* lifetimes for all relevant components

Contrary to the load calculation for electricity, there is no flexible network topology but rather a static 'stack' of buffers which communicate with each other. The gas topology can be visualised as follows:
![20141209_topology_interface_v1_key](https://cloud.githubusercontent.com/assets/1303760/13924571/2a481620-ef85-11e5-855d-befa7bd10f65.png)
The levels, and the connectors have the same structure and functionality at all levels. The attributes included in the above image are variable and are directly determined by the choices the user makes in the [asset page](https://github.com/quintel/etmoses/issues/850#issuecomment-196768311).

Technologies will in general be connected to the lowest level but can also be connected higher up:
![20141209_topology_interface_v1_key](https://cloud.githubusercontent.com/assets/1303760/13924779/e0f6dee2-ef85-11e5-9e40-bdd23ebcd72b.png)

## Relation between energy pressure and volume

For each level, the pressure can be derived from the energy and the volume by using:
```
pressure = constant * energy / volume.
```

Where the `constant` equals 36 [bar * m^3 / kWh].

## Calculation steps

The calculation steps will likely be something like (for each time-step):

1. start at lowest gas level and add/subtract all load of connected technologies.
2. update pressure level by adding the effective amount of gas (kWh) to the current amount of gas and using the above formula. 
3. check if the pressure level is outside of the range which the level can accommodate.
  * IF the pressure is higher than the upper limit of the range, export gas to the higher level by compressing it (with a given efficiency)
  * IF the pressure is lower than the lower limit, import from the higher level by decompressing it (with a given efficiency)
4. keep track of the sign of the flow (did this level push gas up, or did it pull gas down?), the size of the flow and the losses
5. go to the next level

# Average cost of gas connections for households

_For purposes of doing social cost analysis of energy systems with both gas- and electric infrastructure it is necessary to know
average infrastructural cost per household. In phase 1 this is a rough but realistic estimation. In phase 2 it would be possible for users to configurate more advanced settings (f.e. biogasproduction or rural areas). According to tariff experts of Liander the gas tariffs of grid-operators are cost-oriented and so reflect the __average__ cost gas infrastructure per household in standard situations. More information can be found on: [www.liander.nl/consument/aansluitingen/tarieven](https://www.liander.nl/consument/aansluitingen/tarieven)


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
 
__will follow soon__
