# Table of contents
* [Create a new network topology] (https://github.com/quintel/etmoses/wiki/Topologies#create-a-new-network-topology)
* [The topology YAML] (https://github.com/quintel/etmoses/wiki/Topologies#the-topology-yaml)
* [Review the network topology parameters] (https://github.com/quintel/etmoses/wiki/Topologies#Review-the-network-topology-parameters)

In order to create a LES from a local energy scenario as created with the ETM, the scenario has to be coupled to a network topology. You can choose an existing topology or create a new one. All existing topologies can be found under the `Show all` option of the `Topologies` menu. The remainder of this page is used to describe how to create a new topology. At the end of this page it is described how you can review the parameters of the topology if you have chosen to use an existing one.

# Create a new network topology

On the level of a typical LES, the network consists of one or several medium-voltage (MV) networks which support several low-voltage (LV) networks (see Figure 1 below for an example of a network topology).

![image](https://github.com/quintel/etmoses/blob/master/documentation/images/network.png "Example of a network")

The high-voltage (HV) net is assumed to lie outside of the testing ground and serves as a source/sink for demand/supply of electricity for the testing ground as a whole.

### The network topology interface

For applications in a LES, the MV and LV network(s) are most relevant. The HV network is included in the local testing ground only as a connection for the MV network(s) and cannot be further configured. The topology of the local network can be specified by editing a simple nested textfile (YML format). Within this framework it is possible to define:

* the number of MV networks in the testing ground
* the number of LV networks connected to the MV networks
* The number of direct connections to the MV net (for wind-turbines or larger CHP)
...

For details on the syntax of the topology file and all the attributes of the network components please consult the [topology syntax](https://github.com/quintel/etmoses/wiki/Topologies#the-topology-yaml) section below.

An example of a simple network in YML format is given below:

```
---
name: "High Voltage #1"
children:
  - name: "Medium Voltage #1"
    children:
      - name: "MV connection #1"
      - name: "Low Voltage #1"
      - name: "Low Voltage #2"
  - name: "Medium Voltage #2"
    children:
      - name: "Low Voltage #3"
      - name: "Low Voltage #4"
      - name: "Low Voltage #5"
```
The above YML file can be translated into a visual network as seen below:

![image](https://github.com/quintel/etmoses/blob/master/documentation/images/20150409_topology.png)

## Specifying properties of network components

The capacities (and other properties) of transformers between MV  and LV networks can be specified by changing their attributes in the network YML. For all the attributes  of nodes look at the section [Attributes](https://github.com/quintel/etmoses/wiki/Topologies#attributes). Cost, lifetime and stakeholder attributes need to be added so that infrastructure costs are included in the business case.  

```
---
name: "High Voltage #1"
children:
  - name: "Medium Voltage #1"
    children:
      - name: "MV connection #1"
      - name: "Low Voltage #1"
      - name: "Low Voltage #2"
  - name: "Medium Voltage #2"
    children:
      - name: "Low Voltage #3"
        capacity: 0.15              <========== SPECIFIES THE CAPACITY ==========<<<
      - name: "Low Voltage #4"
      - name: "Low Voltage #5"

```
### Units
The convention for units is as follows:

* capacity: **kW**
* demand: **kWh**
* investment_costs: **EUR**


# The topology YAML

As we have seen in the [topology documentation](https://github.com/quintel/etmoses/wiki/Topologies) above, a network structure can be defined in YAML format:

```
---
name: "High Voltage #1"
children:
  - name: "Medium Voltage #1"
    children:
      - name: "MV connection #1"
      - name: "Low Voltage #1"
      - name: "Low Voltage #2"
  - name: "Medium Voltage #2"
    children:
      - name: "Low Voltage #3"
      - name: "Low Voltage #4"
      - name: "Low Voltage #5"
        capacity: 10
        stakeholder: system operator
```

We will now describe the syntax of the topology YAML in detail.

The topolgy YAML starts with three dashes. This is part of the YAML format and signifies the start of a new document (see section 2.2 of [the YAML documentation](http://www.yaml.org/spec/1.2/spec.html)).

Every topology starts with a single link to the high voltage (HV) network. This represents the connection to the 'rest of the world'. The HV net is the first 'node' of the hierarchical network and can branch into other connections as we will see below.


## Attributes
Any component (node) of the network can have the following attributes:

* `name`: a string which is enclosed in quotation marks (""). The 'name' attribute is the first one that needs to be specified and is preceded by a single dash.
* `capacity`: the capacity of the network in kW
* `investment_cost`: the cost of investment in EUR
* `yearly_o_and_m_costs`: the yearly operational and management cost for a certain node.
* `economic_lifetime`: the economic lifetime in years
* `units`: the number of units of the component
* `children`: one or more connections to the rest of the network. The 'children' attribute is the **last** to be specified as it must be followed by the definitions of child nodes.
* `stakeholder`: the 'owner' of the node.

Each attribute has a **keyword** (listed above) and a **value** which are seperated by a colon (':')

## Connecting children
underneath the 'children' keyword (and the colon), the names of the children can be specified. Preceding the 'name' keyword, the YAML expects a **two-space indentation and a single dash followed by a space**. The indentation makes it possible to nest multiple layers of children (and grandchildren etc.)

Keywords following the 'name' keyword need to have the same indentation. This ensures that they are interpreted as part of the same component (node).

## Units
The 'units' keyword has a special function: it multiplies the capacity and investment cost of the component. This can be used to group many components of the same type.
No other attributes of the component are multiplied by the 'units'. This also holds for the 'children'. The user is responsible for keeping things consistent: if a transformator is given a 'units' equal to 200, the children need to be adjusted accordingly.

## Stakeholders
Examples of stakeholders are listed below. The names of the stakeholders have to correspond with the names in the market model used.
* customer
* cooperation
* system operator
* producer
* supplier (usually not associated with a network component)
* aggregator (usually not associated with a network component)
* government (usually not associated with a network component)


# Review the network topology parameters

This is especially relevant when you create a LES with an existing topology. You can review and modify the properties of the topology by going to the `Topology` tab under the `Edit LES` button. The syntax described above can be applied here as well.
