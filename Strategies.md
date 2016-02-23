ETMoses features a list of strategies which change the behaviour of the technologies in your local energy solution (LES). 

# List of definitions

* Local excess: production which is not cancelled by consumption in the same time-step for the same end-point
* Buffering: charging at a time *before* it is strictly necessary in order to make the next trip
* Congestion: one or more cables or transformers between the top node (representing the HV network) and the current node have a load which exceeds their capacity

# Storage in batteries prioritising local PV production
When this strategy is enabled, local excess of solar PV is stored in P2P batteries rather than send back to the electricity grid. 

# Only buffer EVs if network has spare capacity
The default behaviour of electric vehicles (EVs) is that they start buffering as soon as they return from a trip. 
Enabling this strategy will change the default behaviour of EV in one important aspect: EVs will not buffer if it would lead to congestion of the network. 

This is not a guarantee that the EVs don't congest the network, however. If the EVs batteries contain insufficient electricity for the upcoming trip, the needed electricity will be taken from the grid even if that will lead to congestion.

# Only buffer EVs with excess PV production
This strategy tries to use local excess PV production only to buffer EV batteries. Just as with "Only buffer EVs if network has spare capacity", the grid will be used if the battery does not contain enough electricity to make the upcoming trip.

# Storage in electric vehicles
If this strategy is active, EVs will also be able to discharge part of their electricity to the grid. They will retain enough electricity to make the upcoming trip.

# Conversion of local PV excess using P2H

# Conversion of local PV excess using P2G

# Buffering of heat in heat pumps

# Postponing of individual base-load

# Saving of aggregated base-load

# Capping of solar PV

# Switch HHP to gas if congested