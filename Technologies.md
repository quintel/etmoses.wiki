Table of Contents
=================

  * [Technologies](#technologies)
  * [Attributes](#attributes)
  * [Double counting of depreciation costs for space heating and hot water technologies](#double-counting-of-depreciation-costs-for-space-heating-and-hot-water-technologies)

# Technologies

Creating a LES from a scaled scenario in the Energy Transition Model couples the technologies in that scenario to the chosen network topology. All technologies are taken into account in ETMoses, but not all are modelled explicitly. ETMoses models the following technologies explicitly, you can follow the links for more detailed information. All other electrical technologies (like lighting, appliances, etc.) are aggregated in base load profiles (see [[Base loads]] for more details):

- Buffers
  - [Buffer space heating](https://github.com/quintel/etmoses/wiki/Buffers)
  - [Buffer hot water](https://github.com/quintel/etmoses/wiki/Buffers)
- Electricity
  - [Battery](https://github.com/quintel/etmoses/wiki/Batteries#home-battery)
  - [Buidings](https://github.com/quintel/etmoses/wiki/Base-loads)
  - [[Electric car]]
  - [Heat pump for hot water (air)](https://github.com/quintel/etmoses/wiki/Heat-pumps#heat-pumps)
  - [Heat pump for hot water (ground)](https://github.com/quintel/etmoses/wiki/Heat-pumps#heat-pumps)
  - [Heat pump for space heating (air)](https://github.com/quintel/etmoses/wiki/Heat-pumps#heat-pumps)
  - [Heat pump for space heating (ground)](https://github.com/quintel/etmoses/wiki/Heat-pumps#heat-pumps)
  - [Household](https://github.com/quintel/etmoses/wiki/Base-loads)
  - [Households space heater electricity](https://github.com/quintel/etmoses/wiki/Electric-heating-technologies)
  - [Households water heater electricity](https://github.com/quintel/etmoses/wiki/Electric-heating-technologies)
  - [Hybrid heat pump hot water (electricity)](https://github.com/quintel/etmoses/wiki/Heat-pumps#hybrid-heat-pumps)
  - [Hybrid heat pump space heater (electricity)](https://github.com/quintel/etmoses/wiki/Heat-pumps#hybrid-heat-pumps)
  - [Neighbourhood battery](https://github.com/quintel/etmoses/wiki/Batteries#neighbourhood-battery-buurtbatterij)
  - [[Other]]
  - [[Power-To-Gas]]
  - [[Power-To-Heat]]
  - [[Residential PV]]
- Gas
  - [Households space heater combined network gas](https://github.com/quintel/etmoses/wiki/Gas-heating-technologies)
  - [Households space heater network gas](https://github.com/quintel/etmoses/wiki/Gas-heating-technologies)
  - [Households water heater combined network gas](https://github.com/quintel/etmoses/wiki/Gas-heating-technologies)
  - [Households water heater network gas](https://github.com/quintel/etmoses/wiki/Gas-heating-technologies)
  - [Hybrid heat pump hot water (gas)](https://github.com/quintel/etmoses/wiki/Heat-pumps#hybrid-heat-pumps)
  - [Hybrid heat pump space heater (gas)](https://github.com/quintel/etmoses/wiki/Heat-pumps#hybrid-heat-pumps)
- Heat
  - [Households space heater district heating](https://github.com/quintel/etmoses/wiki/Heat-network#user-interface)
  - [Households water heater district heating](https://github.com/quintel/etmoses/wiki/Heat-network#user-interface)

The subsections in this part of the Wiki describe the technologies in more detail.

# Attributes

Each technology is described by a set of attributes which are listed below (see image below).

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160624-technology-matrix.png)

The default values of these technologies have been researched by Quintel and their partners and are described in the subsections of the [[technologies]] section. Not all attributes are applicable to all technologies; when changing the values of these attributes, you should only change those that are already filled out and sometimes add the cost specifications.

- **Profile**: a time profile describing the load that the technology exerts on the network (see [[profiles]] for more details)
- **Output capacity [kW]**
- **Input capacity (electricity) [kW]** 
- **Units**: number of units installed of this technology; all other attributes need to be specified for *one* unit of this technology 
- **O&M costs for ccs per full load hour**: operation & maintenance costs for carbon capture & storage per full load hour
- **O&M Costs per year**: operation & maintenance per year
- **Technical lifetime**
- **Demand [kWh]**: amount of energy produced or consumed annually by the technology
- **Volume [kWh]**: amount of energy that can be stored in the technology
- **Initial investment**: investment costs per unit of the technology
- **O&M costs per full load hour**: operation & maintenance costs per full load hour
- **COP / Efficiency**: coefficient of performance or efficiency of the technology as a decimal number

# Double counting of depreciation costs for space heating and hot water technologies

ETMoses contains several heating technologies that provide both space heating as well as hot water. Both applications of these technologies are modelled separately, meaning that a LES in ETMoses can e.g. contain both a `Households space heater combined network gas` and a `Households water heater combined network gas`, even though in real life this is a single apparatus. By default both 'technologies' in ETMoses will have costs assigned to them, leading to an overestimation of the depreciation costs. One way around it is to change the investment costs of one of the 'technologies' to `0`. Note that the number of units for both 'technologies' is not necessarily the same. We recommend setting the investment costs of the least installed 'technology' to zero.
