Table of Contents
=================

  * [Introduction](#introduction)
  * [User interface](#user-interface)
      * [Gas asset list](#gas-asset-list)
      * [Market model](#market-model)
  * [Results](#results)
    * [Loads and flows](#loads-and-flows)
    * [Business cases](#business-cases)
  * [Modelling approach](#modelling-approach)
    * [Load on the gas network](#load-on-the-gas-network)
      * [Topology](#topology)
      * [Consumption and production](#consumption-and-production)
      * [Storage of gas and bi-directional flow through compressors](#storage-of-gas-and-bi-directional-flow-through-compressors)
    * [Calculator: flow trough levels](#calculator-flow-trough-levels)
    * [Calculation steps](#calculation-steps)
    * [Consumption of gas by various stakeholders (including possible costs)](#consumption-of-gas-by-various-stakeholders-including-possible-costs)
      * [Associating gas-consumption with stakeholders](#associating-gas-consumption-with-stakeholders)
      * [Measuring gas-consumption](#measuring-gas-consumption)
      * [Associating financial transactions to gas-consumption](#associating-financial-transactions-to-gas-consumption)
    * [Production of gas by various stakeholders (including possible benefits)](#production-of-gas-by-various-stakeholders-including-possible-benefits)
    * [Yearly depreciation and maintenance cost of the gas network](#yearly-depreciation-and-maintenance-cost-of-the-gas-network)

# Introduction

When looking at future energy systems the following questions are relevant in the discussions about the gas-infrastructure:

* When building a new neighbourhood: should we invest in gas infrastructure?
* For existing neighbourhoods: should we keep investing in the existing infrastructure? (E.g. in the case of other heating options (e.g. area's with all-electric houses, heat networks)).
* How big are the investments in the electricity network that we can prevent if we keep the current gas network operational? And what would that cost?
* What is the capacity for feeding locally produced gas (hydrogen, biogas) back into the network? 
* What losses are associated with feeding in locally produced and upgraded gas? What happens when the capacity or demand at the pressure level where the gas is fed in is not sufficient?

The gas section in ETMoses was added to help answer these questions. The user interface in ETMoses related to the gas network is discussed first and the results thereafter. The modelling approach  and assumptions related to the gas network are explained at the end of this page.

# User interface

## Gas asset list

When editing a LES, the user is shown the following gas asset list:

![Gas asset list](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_gas_asset_list.png)

The user can select the assets at each pressure level and adjust their properties, such as the type an quantity. The system operator is the default stakeholder. The building year (together with the costs) is used to  calculate the equity value of the gas assets and with the lifetime, when re-investment is needed.

 The default parameters for these assets are derived from the total national gas assets scaled down to the number of gas connections in the LES. The research behind this is documented in this [spreadsheet](http://refman.energytransitionmodel.com/publications/2038). With the 'Rescale assets to gas connections'-button, the user can re-initialise the gas asset list using the current number of gas connection in the LES as a multiplier.

Note: lifetime, initial investment cost and O&M costs are attributes of the assets and are based on internal research from Alliander. Currently, the user cannot change these attributes in the front-end.

### Equity value and Cumulative investment
There are two charts visible below the gas asset list showing:
* Equity value: the remaining value of an asset assuming linear depreciation (value = investment * (1 - age/lifetime) )
* Cumulative investment: the sum of investments needed to renew the current assets after their lifetime has passed

The charts are updated when the user saves the page or presses 'Apply':
![Gas asset charts](https://github.com/quintel/etmoses/blob/master/documentation/images/20160809_gas_asset_charts.png)

These charts can help the user to get a feeling for when would be a good moment to abandon a gas infrastructure and switch to district heating or an all-electric situation.

### Legend for the gas assets

The acronyms used in the gas asset table are explained below:

#### Pipes

- pe_lp: a gas pipe at 125 mbar made out of PE
- pvc_lp: a gas pipe at 125 mbar made out of PVC
- steel_lp: a gas pipe at 125 mbar made out of steel

These three are the most common used materials at the 125 mbar level. 

- pe_hp: a gas pipe at 4 or 8 bar made out of PE
- ductile_iron_hp: a gas pipe at 4 or 8 bar made out of ductile iron
- steel_hp: a gas pipe at 4 or 8 bar made out of steel

These are the most common used materials for gas pipes at 4 and 8 bar.

#### Connectors

- as: afleverstation = delivery station
- has: hoofd afleverstation = main delivery station

For an explanation see this issue: https://github.com/quintel/etmoses/issues/984 

- drs: "drukregelstation" = pressure control station (the connector between 125 mbar and 4 bar).  
- os: "overslagstation" = transfer station (the connector between 4 and 8 bar).
- gos: "gas ontvangst station" = gas reception station (the connector between 8 and 40 bar). 

#### Compressors

Locally produced gas can be fed into the gas network at the lowest pressure level (125 mbar) (see [below](#production-of-gas-by-various-stakeholders-including-possible-benefits) for details). If this production exceeds the consumption at this level, the gas needs to be compressed before it can be transported to the 4 bar level. The same is true for this 4 bar level and for the 8 bar level. In order to compress the gas, a compressor needs to be added to the gas asset list. This compressor needs to be connected to the lower pressure level, i.e. if you want a compressor between the 125 mbar and the 4 bar pressure levels, the compressor needs to be connected to the 125 mbar level. Compressors come in a wide range of capacities and are usually tailored to very specific pressure levels. We found that the specifications that are relevant for ETMoses do not differ that much for these specific pressure levels and decided to base all compressors on the compressor that has been researched within the context of the Energy Transition Model. This research can be found [here](https://github.com/quintel/etdataset-public/blob/master/nodes_source_analyses/energy/energy_compressor_network_gas.converter.xlsx). 

## Market model

In the market model, the user can add transactions based on gas-consumption and connections. More on this can be found in the section [[market models]] and the [modelling approach] (https://github.com/quintel/etmoses/wiki/Gas-network#measuring-gas-consumption) below.

# Results

## Loads and flows 

Two separate charts provide insight in the loads on and flows through the gas network. Both can be found under the `Gas load` tab and an example is shown in the image below.

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160704-screenshot-gas-loads.png)

The lefthand chart (`Load on the gas network`) shows the net load per 15 minutes on all pressure levels. The net load is defined as the net flow per time and expressed in Watts `W`, where net flow is defined as consumption minus production of gas. The righthand chart (`Yearly gas flow`) shows the aggregated net flows throughout the entire year between two pressure levels (`Endpoints <-> 0.125 bar`, `0.125 bar <-> 4 bar`, `4 bar <-> 8 bar` and `8 bar <-> 40 bar').

ETMoses determines the consumption of gas per 15 minutes. This consumption is based on the number of endpoints, the chosen technologies for space heating and hot water and demand profiles for the space heating and hot water consumption. Gas can only be consumed at the endpoints. At the moment endpoints are always connected to the 125 mbar pressure level. Gas can be produced locally by power-to-gas. We assume that this gas is fed in at the 125 mbar pressure level. If this local production of gas is not sufficient to meet the consumption, gas needs to be sourced from higher pressure levels (4 bar, 8 bar and 40 bar). This gas flows from higher pressure levels to lower pressure levels through a connector. If the local production of gas exceeds the demand, this gas has to flow 'upwards' to higher pressure levels. In order to do this, the gas needs to be compressed, for which a compressor needs to be added between these pressure levels. The capacities of connectors and compressors might be limited and could therefore limit the flow of gas from higher to lower and lower to higher pressure levels respectively, resulting in deficits and flaring respectively. (For now we assume that the capacity of all connectors is infinite, so the deficit will be zero.) Finally, compressing gas cannot be done without losses.

The `Yearly gas flow` chart shows all aforementioned aspects of the gas network:

- **Losses**: moving gas from one pressure levels to the other might costs energy, which is modelled as a loss. This item shows how much energy is lost by compressing gas from the lower pressure level to the higher pressure level; we assume that connectors are lossless, i.e. gas flows from higher to lower pressure levels without losses
- **Feed-in**: gas is fed-in at the 125 mbar pressure level; if not all of this gas is consumed at this level, it will be compressed and moved to a higher pressure level if a compressor is installed in the net . The feed-in bar shows how much of this fed-in gas is flowing between the two pressure levels
- **Consumption**: gas is consumed at the end-points of the gas network. If this gas cannot be produced locally, it is sourced from higher pressure levels. This item shows how much consumed gas is flowing through the connector between the two pressure levels
- **Deficit**: if the local production of gas is not sufficient to meet the consumption, gas needs to be sourced from higher pressure levels; if the capacity of the connector is limited, it might happen that not all this gas can be sourced, leading to deficits. For now we assume that the capacity of all connectors is infinite, so the deficit will be zero.
- **Flaring**: locally produced gas can be fed into the 125 mbar pressure level. If not all this gas is consumed at this level, it is compressed and moved to a higher pressure level if a compressor is installed in the net. If the capacity of the compressor is not sufficient to compress all gas, the remaining gas is surplus. This item shows how much gas would be needed to be flared at the interface between two pressure levels. The term flaring is used, because flaring is a method that can be used in these situations, but this hardly happens in practice. Instead the producer will need to feed less into the grid. 

## Business cases

The costs related to the gas network assets and technologies are included in the general business case, just as the gas transactions that you have included in your [[market models]].

# Modelling approach

In this section we explain how the gas system is modelled: the network and the flow of gas, consumption and production, related costs and benefits.  

## Load on the gas network

### Topology
The topology of the gas-network is very much circular/meshed: 
![et-moses__voorbereiding_sparringsessie_ontwikkeling_gasinfra_-_chael_kruip_quintel_com_-_quintel_intelligence_mail](https://cloud.githubusercontent.com/assets/1303760/13667067/0bfba1b0-e6b5-11e5-8f8d-08b131a2ba1f.png)

Many routes can be taken from one point in the network to another. This suggests the following simplifying assumption: we describe the gas network primarily by its different pressure-levels. Contrary to what the above image suggests, we have decided to use `125 mbar` as the lowest pressure level for now; more details on this can be found in https://github.com/quintel/etmoses/issues/1201.

### Consumption and production
At the lowest level, gas can be extracted or fed into the network. Higher levels accommodate the flow subject to possible constraints related to the connections between the levels. Compressors have limited capacity, but for now we assume that the capacity of all connectors is infinite.

### Storage of gas and bi-directional flow through compressors
In practice the potential for 'passive buffering', that is storing gas in the pipes of a pressure level without using compression, is negligible compared to the potential for 'dynamic buffering', which uses compression.
ETMoses therefore compresses locally fed-in gas using compressors to move gas upward from the lowest to the highest level, unless the gas is consumed again at an intermediate level. In reality there are no compressors between different pressure levels in the grid yet, as local infeed of gas has been limited and compression has high costs. 

## Calculator: flow trough levels

In order to calculate the potential for storing gas and the losses associated with feeding-in of locally produced gas, the following attributes have to be known for each pressure level:

* capacity for extraction (consumption) [kW]: The capacity of extraction is assumed to be unlimited
* capacity for feed-in [kW]: The capacity for feed-in is limited by the installed capacity of compressors
* losses for compression of feed-in [kW]: These are caused by capacity or demand constraints at the lower pressure level. Losses are assumed to be 3% per compression-step

Contrary to the load calculation for electricity, there is no flexible network topology but rather a static 'stack' of buffers which communicate with each other. The gas topology can be visualised as follows:

![20141209_topology_interface_v1_key](https://github.com/quintel/etmoses/blob/master/documentation/images/20160705_gas_flow_levels.png)

The levels, and the connectors have the same structure and functionality at all levels. The attributes included in the above image are variable and are directly determined by the choices the user makes in the [asset page](https://github.com/quintel/etmoses/issues/850#issuecomment-196768311).

## Calculation steps

The calculation steps are (for each time-step):

1. start at lowest gas level and add/subtract all load of connected gas-technologies.
2. check sign of load:
  * if net consumption, import from higher level and go to step 4, 
  * if net production, pressurise gas constrained by compressor capacity and subtract losses.
3. keep track of the size of the flow and the losses and store them.
4. go to the next level.

## Consumption of gas by various stakeholders (including possible costs)

In this section we describe how the consumption of gas as a commodity by stakeholders is taken into account. To do this we need to explain how:
* Gas-consumption is associated with a stakeholder
* Gas-consumption is measured
* Gas-consumption is taken into account in market models and business cases

### Associating gas-consumption with stakeholders
Consumption takes place at the lowest (125 millibar) pressure level of the gas network. An end-point of the electricity network topology is 'connected' to the gas network *if there is at least one gas-technology attached to that end-point*.
The number of gas-connections is determined similarly to the number of connection for the electricity network: the number of base-load technologies is used as a proxy. More information on the number of gas connections can be found [here] (https://github.com/quintel/etmoses/wiki/Networks#number-of-gas-connections).

### Measuring gas-consumption
The user can add transactions in the Market Model based on gas-consumption by adding a new line and selecting gas-consumption as a measure:
![Gas consumption in the Market Model](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_gas_consumption_transaction.png)

The gas consumption is measured for all the end-nodes in the electricity topology which are also gas-connections (see previous section) which belong to the stakeholder which is selected under "measured at stakeholder".

### Associating financial transactions to gas-consumption
Gas-consumption transactions between stakeholders can be based on the following tariffs:
* Fixed price
* Price profile
* Merit-order price (note that this is the electricity Merit-Order price!)

## Production of gas by various stakeholders (including possible benefits)

Local production of gas can be fed into the network at the lowest (125 millibar) level by using a [[power to gas]] (P2G) installation. Power to gas produces hydrogen. For now, it is assumed that this hydrogen can be fed into the gas network direclty. We treat hydrogen (and other gas) purely energetically at this moment. The mixing fraction, Wobbe index etc. are not taken into account. In reality hydrogen cannot be directly fed back into the grid. Extra upgrading or mixing with natural gas is needed, as the network can only accomodate gas within certain limits / composition.

Similar to the consumption of gas, production of gas (by any stakeholder associated with an end-point of the topology where gas is fed into the network) can be used in market model transactions. 

Gas-production transactions between stakeholders can be based on the following tariffs:
* Fixed price
* Price profile
* Merit-order price (note that this is the electricity Merit-Order price!)

## Yearly depreciation and maintenance cost of the gas network

 An important aspect of the business cases are the yearly costs due to depreciation and fixed yearly operation and maintenance. Similar to the yearly costs of other technologies and assets, the yearly costs for gas infrastructure are calculated as:
```
yearly_costs = depreciation_costs + om_costs_per_year
```
Where the `om_costs_per_year` are the annual fixed operation and maintenance costs. The depreciation costs are defined as
```
depreciation_costs = initial_investment / technical_lifetime
```
The total yearly costs are added to the [[business cases]] for the stakeholder(s) which own(s) (part of) the gas network. The stakeholder can be chosen per asset in the gas asset list:

The total yearly costs per stakeholder are shown on the diagonal of the business case matrix:
![Business case matrix: the yearly cash-flows between all stakeholders are shown here. Diagonals show the yearly depreciation costs plus fixed operation and maintenance costs.](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_business_case_matrix.png)

NOTE: `technical_lifetime`,  `initial_investment` and `om_costs_per_year` are attributes of the assets and are based on [internal research from Alliander](http://refman.energytransitionmodel.com/publications/2038). Currently, the user cannot change these attributes in the front-end.

The cost attributes for different types of pipes are summarised in the table below:

|Attribute|Investment [EUR/m]|Yearly O&M costs [EUR/y/m]|Lifetime [y]|Pressure level(s) [bar]| 
|---|---|---|---|---|
|PE-hp|210|1|55|4, 8|
|steel-hp|290|1|55|4, 8|
|ductile-iron-hp|?|1|55|4, 8|
|PE-lp|130|1|45|0.1|
|PVC-lp|120|0.5|45|0.1|
|steel-lp|?|0.5|45|0.1|

The costs attributes for connectors between pressure levels are summarised in the table below:

Asset|	Investment [EUR]| Yearly O&M costs [EUR/y]|	Lifetime [y]|
|---|---|---|---|---|
|GOS *|	100|	3850|	- |
|OS|	35000|	730|	30|
|DRS| 	35000|	730|	30|
|AS|	7600|	210|	30|
|HAS|	7600|	210|	30|

\* The equipment is owned by the TSO, the building and surrounding area is owned and maintained by the DSO

The following table indicates at which pressure levels the various connectors operate:

| Abbreviation | Name                     | Connection                         | 
|--------------|--------------------------|------------------------------------| 
| GOS          | Gas Transfer Station     | 40 bar --> 8 bar                   | 
|              | Gas Overslag Station     |                                    | 
| OS           | Transfer Station         | 8 bar --> 4 bar                    | 
|              | Overslag Station         |                                    | 
| DRS          | District Contral Station | 4+ bar --> 100 mbar                | 
|              | District Regel Station   |                                    | 
| HAS          | Main Delivery Station    | Bulk Consumers (Grootverbruikers)  | 
|              | Hoofd Aflever Station    |                                    | 
| AS           | Delivery Station         | Small Consumers (Kleinverbruikers) | 
|              | Aflever Station          |                                    | 

