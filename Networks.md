Table of Contents
=================

  * [Introduction](#introduction)
  * [Number of connections](#number-of-connections)
    * [Number of electricity connections](#number-of-electricity-connections)
    * [Number of gas connections](#number-of-gas-connections)
    * [Number of heat connections](#number-of-heat-connections)

# Introduction

ETMoses explicitly models all three relevant energy networks: the [[electricity network]], the [[gas network]] and the [[heat network]]. This allows for comparison of different options to distribute and use energy and makes it possible to exchange energy between the network to avoid congestion on one of them. Details on these networks can be found in the specific subsections.

# Number of connections

ETMoses determines the number of connections to the electricity, gas and heat network from the topology and the connected technologies. The number of connections is an important parameter in most [[market models]]. The sections below describe how the number of connections are determined for each of the networks.

## Number of electricity connections



## Number of gas connections


## Number of heat connections

The number of heat connections belonging to a specific stakeholder is determined as the maximum of the number of units `Households space heater district heating` and `Households water heater district heating` in the technology matrix for all nodes that are associated with that stakeholder.

For more details see [here](https://github.com/quintel/etmoses/wiki/Heat-network#number-of-heat-network-connections).




