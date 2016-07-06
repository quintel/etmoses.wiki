Creating a LES from a scaled scenario in the Energy Transition Model couples the technologies in that scenario to the chosen network topology. All technologies are taken into account in ETMoses, but not all are modelled explicitly. ETMoses models the following technologies explicitly:

- Electrical technologies
  - [Electric car] (https://github.com/quintel/etmoses/wiki/Electric-vehicles)
  - Heat pump for hot water (air)
  - Heat pump for hot water (ground)
  - Heat pump for space heating (air)
  - Heat pump for space heating (ground)
  - Households space heater electricity
  - Households water heater electricity
  - Households space heater district heating
  - Households water heater district heating 
  - [Neighbourhood battery] (https://github.com/quintel/etmoses/wiki/Batteries#neighbourhood-battery-buurtbatterij)
  - [Residential PV] (https://github.com/quintel/etmoses/wiki/Solar-panels)
  - Other
- [Gas technologies] (https://github.com/quintel/etmoses/wiki/Gas-technologies)
  - Households space heater combined network gas
  - Households space heater network gas
  - Households water heater combined network gas
  - Households water heater fuel cell chp gas
  - Households water heater network gas
- Hybrid technologies (electricity and gas)
  - Hybrid heat pump hot water
  - Hybrid heat pump space heater
- Flexibility technologies
  - [Battery] (https://github.com/quintel/etmoses/wiki/Batteries#)
  - [Power-to-gas] (https://github.com/quintel/etmoses/wiki/Power-to-gas)
  - [Power-to-heat] (https://github.com/quintel/etmoses/wiki/Power-to-heat)
- [Buffers] (https://github.com/quintel/etmoses/wiki/Buffers)
  - Buffer space heating
  - Buffer hot water

All other electrical technologies (like lighting, appliances, etc.) are aggregated in base load profiles for which you can select one the following three (see [[Base loads]] for more details):

- Household (i.e. modelled profiles for a single household)
- Household aggregated (i.e. EDSN profile which will be used when at least 30 households are connected to an end-point)
- Buildings (i.e. EDSN profile for buildings)

The subsections in this part of the Wiki describe the technologies in more detail.


The meaningfulness of the results from ETMoses highly depends on the quality of the input data. Generally speaking this input data consists of technical and financial specifications for the various technologies that can be used in ETMoses as well as time profiles for the time depending parameters like load, price and behavior. Users can change specifications and add their own profiles or use the defaults available in ETMoses. You can find more details about the [[modelling approach]] of ETMoses in its dedicated section; documentation on the technologies, default parameters and sources behind the data can be found in the subsection of the [[technologies]] section.

