Table of Contents
=================

  * [Loads on the electricity network](#loads-on-the-electricity-network)
    * [Load chart](#load-chart)
    * [Stacked load chart](#stacked-load-chart)
    * [Individual load](#individual-load)
    * [Strategies](#strategies)
  * [Loads on the gas network](#loads-on-the-gas-network)
  * [Heat load](#heat-load)

# Loads on the electricity network

## Load chart

ETMoses calculates the load on the network as a result of the technologies installed for each time step (the usual time resolution in ETMoses is 15 minutes). These loads are calculated bottom-up and propagated to the nodes higher up in the network topology. You can view the load on a specific node, by selecting it in the topology. In the image below, the load on node 'Households 1' is shown. You can select the week for which you would like to view the load for a specific week. Furthermore you can view the capacity of the electricity network at that node by selecting the `Capacity` option at the top of the load chart. Components / nodes that exceed their capacity also show up in red in the topology overview. Finally, for the end-points of the topology, you can also select to view the gas load on the gas network. All other gas loads and flows are shown in a separate chart (see [Loads on the gas network] (https://github.com/quintel/etmoses/wiki/Loads-and-flows#loads-on-the-gas-network)).

Several more views of the electricity load chart are available and described in the sections below.

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160704-screenshot-loads.png)

## Stacked load chart

The load curves for all technologies are shown and add up to the total load (see image below).

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160704-screenshot-stacked-loads.png)

## Individual load

The load profiles for all technologies are show on the same scale.

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160704-screenshot-individual-loads.png)

## Strategies

ETMoses allows the user to apply several strategies to mitigate potential congestion of the networks. These [[strategies]] are described in a dedicated section. The results of these strategies can be viewed in the load chart as well. Selecting the options `Electricity (with strategies)` or `Gas (with strategies)` brings up a second load curve. The difference between the original load curve and the curve with strategies shows the effect of these strategies.

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160704-screenshot-strategies.png)

# Loads on the gas network

The gas network follows a different topology that the electricity network (see [[gas network]] for more details); only the end-points are the same. The load on the gas network can be viewed by going to the `Gas load` tab.

![](https://raw.githubusercontent.com/quintel/etmoses/master/documentation/images/20160809_yearly_gas_load.png)

The following aspects of the gas network are shown in the chart above:
* **Losses**: moving gas from one pressure levels to the other might costs energy, which is modelled as a loss. This item shows how much energy is lost by compressing gas from the lower pressure level to the higher pressure level; we assume that connectors are lossless, i.e. gas flows from higher to lower pressure levels without losses
* **Feed-in**: gas is fed-in at the 125 mbar pressure level; if not all of this gas is consumed at this level, it will be compressed and moved to a higher pressure level. The feed-in bar shows how much of this fed-in gas is flowing between the two pressure levels
* **Consumption**: gas is consumed at the end-points of the gas network. If this gas cannot be produced locally, it is sourced from higher pressure levels. This item shows how much consumed gas is flowing through the connector between the two pressure levels
* **Deficit**: if the local production of gas is not sufficient to meet the consumption, gas needs to be sourced from higher pressure levels; if the capacity of the connector is limited, it might happen that not all this gas can be sourced, leading to deficits. For now we assume that the capacity of all connectors is infinite
* **Flaring**: locally produced gas can be fed into the 125 mbar pressure level. If not all this gas is consumed at this level, it can be compressed and flow to a higher pressure level if a compressor is installed in the net. If the capacity of the compressor is not sufficient to compress all gas, the remaining gas is surplus. This item shows how much gas would be needed to be flared at the interface between two pressure levels. The term flaring is used, because flaring is a method that can be used in these situations, but this hardly happens in practice. Instead the producer will need to feed less into the grid.

More information on this can be found in the [gas network section](https://github.com/quintel/etmoses/wiki/Gas-network#loads-and-flows).

# Heat load
The heat load can be reviewed under `Heat load` tab in the main page of ETMoses; an example is shown in the image below.
![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160706-screenshot-heat-loads.png)
The chart shows consumption of heat (subdivided in space heating and hot water) as positive numbers, production is plotted as negative numbers. If production and consumption do not match, the production deficit is plotted in red. All heat produced 'behind the connection' is aggregated as "Locally produced heat". 
If a heat network is present in the LES, the heat produced by the various must-run and dispatchable sources that feed the network are shown individually. If buffering technologies (such as heat pumps) are installed, the buffers actively play a role in balancing demand and supply of heat. Buffers can both consume and produce and are shown in green.

The user can view the load of each week of the year and zoom in for higher resolution. 
A yearly view is not yet supported. 