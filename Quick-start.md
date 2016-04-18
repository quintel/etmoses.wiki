# Quick start guide

## Why ETMoses?

As the energy landscape around us changes rapidly, this has a great impact on the energy systems on a local level. ETMoses has been developed to model these local energy solutions and explore the impact of changing the technologies. ETMoses also allows you to implement a variety of strategies and implement new market models to negotiate the limits of your energy infrastructure (electricity and gas network).

Creating a new Local Energy Solution (LES) can be time consuming. Should you first want to explore the full potential of ETMoses, you can also choose to open an existing LES. You can skip the first two steps of the quick start guide below and jump to step 3.

## Quick start guide

### Step 1: Create your national context

The national context is very important for your local energy solution (LES). Hence, every LES starts by setting this national scene using the [Energy Transition Model](http://energytransitionmodel.com) (ETM). 
You can start a new scenario or start an existing a scenario in the [professional version](http://pro.energytransitionmodel.com) of the ETM as shown in the image below. Specific information on how to use the ETM can be found in the [documentation section](https://github.com/quintel/documentation).

![Start a new or existing scenario in the professional version of the ETM](https://github.com/quintel/etmoses/blob/master/documentation/images/20160418-screenshot-start-a-scenario.png)


### Step 2: Create your LES

Once you are satisfied with the national scenario that you have created in *step 1*, you can create a LES from this scenario. This involves several steps that are described below.

#### Scale the national scenario to the size of your LES
First up, you have to scale your scenario to the size of your LES. Scaling is done based on the number of residences in your LES compared to the number of residences in the national scenario. You can find the scaling functionality under `Settings -> Scale this scenario`. This opens the interface displayed below.

![Scaling interface in the Energy Transition Model](https://github.com/quintel/etmoses/blob/master/documentation/images/20160418-screenshot-scaling-interface.png)

You can chooses to include or exclude the industry, agriculture and energy sector from your LES. If you choose to include a sector, this sector is scaled with the same scaling factor described above. Once you have scaled your scenario, you can continue to edit your testing ground scenario by adding, for example, more electric vehicles and solar panels.

#### Open your scenario in ETMoses

Once you have finished you local scenario, you can open this scenario and start creating a LES from it. You can open you scenario in ETMoses by selecting `Settings -> Save and open as local energy solution`. This opens the following interface.

![Create a LES from your local scenario](https://github.com/quintel/etmoses/blob/master/documentation/images/20160418-screenshot-create-LES.png)

#### Specify the electricity network
The exact layout and capacities of the electricity network are key to determine if this network can accommodate the electrical technologies that you have installed in your scenario. You can select the network for your LES under Topology as shown in the image above. You can also create a new topology under `Profiles -> Create new`. There you can define the structure of the electricity network and the capacities of its components. For instance, if you want to model every household in your testing ground as a separate connection to the network, you will have to specify these connections here.

#### Specify the market model


#### Connect the testing ground scenario to the network
Connect the households and technologies in your testing ground scenario to the network by specifying which end-point of the network 'holds' which households and/or technologies. The application will make a suggestion for you which you can edit manually. Note that the application assigns load profiles to your technologies and base-load profiles to your households. You can view and edit these profiles in the [profile interface].

*Step 3* describes how to open an existing LES. Since you have already created your own, you jump straight to *step 4*.

### Step 3: Open an existing LES

As creating your own LES can be time consuming, you can also open an existing LES. This is done through the *Local Energy Solutions* menu as shown in the image below.

![Open an existing LES](https://github.com/quintel/etmoses/blob/master/documentation/images/20160418-screenshot-open-existing-LES.png)


### Step 4: Explore your LES

#### Step 4a: Calculate load on the network
The load calculation interface (see image) shows you what the load on each of the components of your network is for each timesteptime step in the calculation (usually every hour in the year). 

#### Step 4b: Strategies


#### Step 4c: Market Models

### Step 5: Scale up

#### Step 5a: Scale the testing ground scenario up to national size
Scale your testing ground scenario to national size by pressing the "creatcreate national scenario" button: When scaling your testing ground scenario up to national size, the changes in number of households, solar PV panels, heat pumps and electric vehicles are translated to slider settings in the ETM interface. Optionally excluded sectors are re-introduced from the original national scenario.

#### Step 5b: Merge testing ground scenario with a national scenario
In the "scenario merging interface" (see image below), one or several scenario'sscenarios can be merged. For each scenario, a weighting factor can be specified which determines in which ratio the scenario's will be 'mixed'. Specify equal weights for two the national and the testing ground scenario, for example, to mix them with a 50/50 ratio.