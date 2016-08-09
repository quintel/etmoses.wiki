Table of Contents
=================

  * [Introduction](#introduction)
  * [Modelling approach](#modelling-approach)
  * [Profiles for buffers (space heating and hot water)](#profiles-for-buffers-space-heating-and-hot-water)
  * [Technologies](#technologies)
    * [Space heating](#space-heating)
    * [Hot water](#hot-water)
  * [Rules](#rules)
  * [Mathematical relations](#mathematical-relations)
    * [Relations between volume, temperature and energy](#relations-between-volume-temperature-and-energy)
    * [Other relations](#other-relations)
  * [Regimes](#regimes)
    * [The 'mixing' regime](#the-mixing-regime)
    * [The 'cooling' regime](#the-cooling-regime)
    * [The 'heating/cooling' regime](#the-heatingcooling-regime)
      * [The 'heating' regime](#the-heating-regime)
  * [Regimes within the time step](#regimes-within-the-time-step)
    * [The 'mixing' regime](#the-mixing-regime-1)
    * [The 'cooling' regime](#the-cooling-regime-1)
      * [Case 1: T_low is not reached](#case-1-t_low-is-not-reached)
      * [Case 2: T_low is reached](#case-2-t_low-is-reached)
    * [The 'heating/cooling' regime](#the-heatingcooling-regime-1)
      * [Case 1: C_hp &gt; C_d](#case-1-c_hp--c_d)
      * [Case 1: C_hp &lt; C_d](#case-1-c_hp--c_d-1)
    * [The 'heating' regime](#the-heating-regime-1)
  * [Warnings](#warnings)
  * [Example #1: E_d &lt; E_b (T_b - T_low), T_d &lt; T_low](#example-1-e_d--e_b-t_b---t_low-t_d--t_low)
      * [Setup:](#setup)
      * [What happens:](#what-happens)
  * [Example #2: E_d &lt; E_b (T_b - T_low), T_d &gt; T_low](#example-2-e_d--e_b-t_b---t_low-t_d--t_low)
      * [Setup:](#setup-1)

# Introduction

All space heating and hot water demand in ETMoses is supplied through a so-called buffer. ETMoses contains two types of buffers; one for space heating and one for hot water which can be added in the technology matrix. A profile has to be assigned to these buffers describing the space heating or hot water demand for each time step throughout the year. Several pre-defined profiles are available in ETMoses. In addition to a profile, a (storage) volume needs to be assigned to the buffer to describe how much energy the buffer can store. This volume can be `0` to represent the case when there is no buffer. The user can also assign cost to the buffer themselves, this isn't done automatically. There are seperate buffers for hot water and heating modelled, be careful for [doube counting the costs] (https://github.com/quintel/etmoses/wiki/Technologies#double-counting-of-depreciation-costs-for-space-heating-and-hot-water-technologies).

Heat can be supplied to these buffers by the following heating technologies. Details of these technologies can be found in the respective sections of this Wiki.

- [[Heat pumps]]
- [[Electric heating technologies]]
- [[Power to heat]]
- [[Gas heating technologies]]
- [[Heat network]]

These technologies are either boosting or buffering. Boosting technologies fulfill the space heating or hot water demand instantly; buffering technologies fill the buffer, such that the energy content of the buffer can be used to fulfill the demand for space heating or hot water at a later moment. Several [[strategies]] are available to make efficient use of the available storage volume in the buffers.

Three attributes are important in describing a buffer: the output capacity, the demand and the volume.
- The output capacity is defined as the amount of energy that can be extracted from the buffer per unit of time; the default value is `10 kW`.
- If the buffers are inherited from the energy scenario in the Energy Transition Model, the demand is set to the average annual space heating or hot water demand per households. If a new buffer is added, the demand is left blank and it is up to the user to fill out this attribute
- The volume per buffer (in kWh) is the equivalent of heating 100 liter of water from 15 degrees centigrade to 40 degrees and 50 degrees centigrade for space heating and hot water respectively

Note that hybrid heat pumps should be assigned their own buffer as discussed in more detail in https://github.com/quintel/etmoses/issues/1159.

# Modelling approach

Each household generally has **two** buffers that contain heat: one for space heating and one for domestic hot water consumption. 
The buffers are linked to a demand/use profile which describes how much energy is requested by the household in every time step. This heat can be fulfilled by the buffer and/or other heating technologies. One or more technologies can be attached to a buffer to 'charge' it. The instantaneous temperature of the buffer can vary between T_min and T_max and is called "T_buffer".

The buffers are characterized by the following specifications:

| Buffer |Size| T_min |T_max | T_low | T_high |Profiles | Allowed technologies |
|---|---|---|---|---|---|---|---|
|Space heating|100 liter *|15|60 |30 |40|heating demand|space heating technologies|
|Domestic hot water|100 liter *|15|90 |35 |50|hot water demand|hot water technologies|

