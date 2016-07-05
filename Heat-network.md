The heat network is currently still in Beta and therefore only available on the [Beta server](https://beta-moses.energytransitionmodel.com).

Roughly speaking the heat-network story could go as follows:
* The user sets a certain percentage of heat-network use in the ETM:
<img width="456" alt="energy_transition_model_-_your_free__independent__comprehensive__fact-based_scenario_builder_" src="https://cloud.githubusercontent.com/assets/1303760/15249660/06582c6c-1921-11e6-8d36-a60458eb1288.png">
and
<img width="472" alt="energy_transition_model_-_your_free__independent__comprehensive__fact-based_scenario_builder_" src="https://cloud.githubusercontent.com/assets/1303760/15249673/1ed4eb72-1921-11e6-9d42-90f4aae22ee5.png">

* Now, the use must specify how the number of heat exchangers (connections to the heat network) are coupled to buffers.
* Next the user chooses how the heat net is supplied:
<img width="459" alt="energy_transition_model_-_your_free__independent__comprehensive__fact-based_scenario_builder_" src="https://cloud.githubusercontent.com/assets/1303760/15249700/3be05c92-1921-11e6-9b9a-c2e152b2b633.png">
 
Note that the heat network can also be supplied with heat from excesses in agriculture, industry and central production! 
* When the user opens the (scaled) ETM scenario in ETMoses, the number of connections is imported as a number of heat-exchangers for space heating and a(nother) number for hot water.
* The different sources for heat that feed the heat network are also imported and shown in a table. A first rough draft of which looks like:
<img width="796" alt="20150513_etmoses_sprint3_v7_pptx" src="https://cloud.githubusercontent.com/assets/1303760/15249787/ccd1af80-1921-11e6-8f12-9ffefdfda6bd.png">
* The user can edit several things:
  * Installed capacities
  * Profiles (for the non-dispatchables, plants without a profile should be dispatchable)
  * CAPEX
  * OPEX
  * Distance between the source and the feed-in point of the network
  * Owner (stakeholder that pays for the thing)
  * Priority (for dispatchables)
* The distance to the source(s) is used to calculate the costs of primary infrastructure (the transmission pipe between the source(s) and the secondary (distribution) network)
* OPEX is a good starting point for the (fixed) cost of heat in EUR/kWh
* CAPEX can be used to quantify the yearly cost for the sources (which the owner must pay)
* The cost of the secondary infrastructure follows from the number of connections and some basic assumptions on the types of houses and the geography of the area.
* After the user has specified which buffers are connected to the heat network and what sources feed the network, the heat-load can be calculated: the non-dispatchables (excess heat from electricity production and must-run) will input heat into the network (which has a certain buffer size), the demand will extract heat, the mismatch will be covered (if possible) by the dispatchables of the heat-network.
* The load (supply and demand) is shown for the end-points of the network in a chart. Possibly, a year total chart shows the fractions of heat production from various sources.

# Costs

The costs of the different components in the heat network are based on expert data from Alliander. The spreadsheet with the resulting costs and the underlying analysis can be found [here](http://refman.energytransitionmodel.com/publications/2039).
