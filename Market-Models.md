As the technologies and the associated networks in a local energy solution change, so will the business cases for the different stakeholders. These business cases will very likely determine the willingness of the stakeholders to participate in a specific solution and thus determine the success of that solution. In addition to modelling the technical details of a local energy solution, ETMoses has the capability to define financial relations between the different stakeholders in a local energy solution. The financial relations constitute a so called market model. Based on the technical properties of a LES and the market model, the business case for each stakeholder is calculated. The [[business cases]] are described in a separate section. This section is all about the market models themselves.

# Table of contents
- [Market models](https://github.com/quintel/etmoses/wiki/Market-Models#Market-models)
- [Attributes](https://github.com/quintel/etmoses/wiki/Market-Models#attributes)
- [Measures](https://github.com/quintel/etmoses/wiki/Market-Models#measures)
- [Tariffs](https://github.com/quintel/etmoses/wiki/Market-Models#tariffs)

# Market models

You can create a new market model or open an existing one from the `Market Models` menu. The image below shows the most simple market model possible, consisting of just one financial relation. Users can add as many relations to the market model as they want. In the sections below, the properties of these relations are described.

![Simple market model as defined in ETMoses](https://github.com/quintel/etmoses/blob/master/documentation/images/20160420-screenshot-market-model.png)

# Attributes

Each relation in a market model is described by the following five attributes. The [measures](https://github.com/quintel/etmoses/wiki/Market-Models#measures) and [tariffs](https://github.com/quintel/etmoses/wiki/Market-Models#tariffs)
 are described in more detail in separate sections.

1. **Payer**: Each relation is a financial transaction between two stakeholders; one paying and one receiving money. The *payer* is the stakeholder that has to pay for the measure

2. **Payee**: The stakeholder that receives payment for the measure

3. **Measure**: several pre-defined measures, e.g. *kWh of electricity consumed*, *number of gas connections* or *flexibility realised*

4. **Applied to stakeholder**: allows you to define at which stakeholder the measure is actually measured.

5. **Tariff**: choose from a fixed tariff, a user-defined price curve or merit order price curve as calculated for your local scenario in the Energy Transition Model

You can add as much relations or rules to a market model as you would like. The results are displayed in the main page of your LES (the businesscase) and are recalculated every time you change your LES.


# Measures

1. **Gas kWh consumed**: assign a price to the gas consumption
2. **Gas kWh produced**: assign a price to the gas production
3. **Annual maximum kW load ("contracted")**: assign a price to to maximum load as determined on an annual basis (this measure only works with a fixed price)
4. **Flexibility potential**: assign a price to the available flexibility in kWh
5. **Flexibility realised**: assign a price to the actual flexibility realised in kWh
6. **Instantaneous load**: assign a price to the instantaneous load in kW
7. **Monthly maximum kW load**: assign a price to to maximum load as determined on an monthly basis (this measure only works with a fixed price)
8. **Number of electricity connections**: assign a price for the number of electricity connections (this measure only works with a fixed price)
9. **Number of gas connections**: assign a price for the number of gas connections (this measure only works with a fixed price)
10. **kWh of electricity consumed**: assign a price to the electricity consumption
11. **kWh of electricity produced**: assign a price to the electricity production


# Tariffs

It is possible to select one of three tariffs for each relation in the market model. These three tariffs are:

1. **Fixed-rate**: a user-defined fixed rate assigned to the measure.

2. **Price curve**: a time dependent price curve is assigned to the measure. These price curves or financial profiles are described in detail in the [[Profiles]] page of this Wiki.

3. **Merit price**: the merit order price is calculated based on the electricity producers that were transferred from the local energy scenario to the LES. If the electricity consumption or production changes, the merit order is re-run to determine the price per **kWh** on a 15 minute basis.