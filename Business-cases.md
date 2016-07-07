One of the key features of ETMoses is its ability to determine the business cases for the stakeholders in a local energy solution (LES). These business cases are calculated based on the technologies, networks and strategies available in the LES ad well as on the market model. The latter is described in the [[market models]] section.

Two types of costs are taken into account in the business case:
- depreciation costs
- costs as a result of the financial relations defined in the [[market models]]

The depreciation costs are calculated as follows:
```
depreciation_costs = initial_investment / technical_lifetime + om_costs_per_year
```
where the `initial_investment`, `technical_lifetime` and `om_costs_per_year` are the initial investment costs, the technical lifetime and the annual fixed operation and maintenance, as defined for each technology and for the assets in the electricity, gas and heat network. The depreciation costs are added to the business cases for the stakeholder(s) which own(s) (part of) these technologies and/or networks.

The resulting business case is displayed at two places in the ETMoses interface:

1. Under the `Business case` tab, as can be seen in the image below. The table summarizes the business case as a result of depreciation costs and all financial relations in the market model.
![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160704-screenshot-business-case.png)
Here you can also compare the business case for your LES with that of another LES. This allows you to see the effect of different technologies, strategies and market models and decide on the best future for you local energy system.

2. Under the `Business case` tab when editing a LES. An example of the table that can be found there is shown below. This table gives more insight into the payments from one stakeholder to another. In addition, the depreciation costs for all technologies in the nodes belonging to a specific stakeholder are shown. Finally, you can add freeform costs, e.g. to take un-modelled avoided costs into account. These freeform costs are shown as the `Correction` in the business case table described under 1.

![](https://github.com/quintel/etmoses/blob/master/documentation/images/20160604_business_case_matrix.png)