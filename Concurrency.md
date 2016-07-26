Table of Contents
=================

  * [Introduction](#introduction)
  * [Interface](#interface)
  * [Profiles](#profiles)
  * [Rules](#rules)
    * [Connectedness to the topology](#connectedness-to-the-topology)
  * [Examples](#examples)
    * [Example 1:](#example-1)
    * [Example 2:](#example-2)

# Introduction

All technologies that are modelled in ETMoses have a load profile assigned to them. This profile determines how much load this technology exerts on the network for each time step. If you install multiple units of the same technology (see [here](https://github.com/quintel/etmoses/wiki/Local-Energy-Solutions#connecting-technologies-to-the-network) on how to do so), these will all have the same profile assigned. One can wonder how realistic this is. ETMoses therefore has the possibility to set the concurrency for a number of technologies.

Concurrency determines how 'simultaneous' technologies behave. If concurrency is maximal, all technologies in the local energy solution (LES) are assigned the same behaviour as described by a profile. If concurrency is minimal, the technologies are assigned as many different profiles (behaviours) as possible. 

# Interface

The concurrency can be maximised or minimised with a toggle switch in the technology interface (see the image below).

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160705-screenshot-concurrency.png)

# Profiles

ETMoses will select as many different [[profiles]] as possible from its database. Adding more profiles to the database will allow ETMoses to further minimise concurrency with large number of technologies. If a LES contains 10 electric vehicles (EVs), the application needs at least 10 unique profiles to assign each EV its own profile (minimising the concurrency of EV behaviour).

# Rules

## Connectedness to the topology

Changing concurrency will not change how technologies are connected to the end-points of the topology.

# Examples
## Example 1: 

A LES contains 5 EVs, and there are 10 possible EV-profiles available to ETMoses. All EVs are connected to the same end-point.

* Maximum concurrency: all 5 EVs use the same profile. They are treated as one group with units=5
* Minimum concurrency: the 5 EVs are split into 5 individual technologies with units=1 and individual profiles

## Example 2: 

A LES contains 50 EVs, and there are 10 possible EV-profiles available to ETMoses. All EVs are connected to the same end-point.

* Maximum concurrency: all 50 EVs use the same profile. They are treated as one group with units=50
* Minimum concurrency: the 50 EVs are split into 5 groups with units=10 and one profile per group

