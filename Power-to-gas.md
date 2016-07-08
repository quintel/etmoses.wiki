Power to gas can be used in ETMoses to convert (excess) electricity to hydrogen. Power to gas can be applied by using the strategy `Conversion of local PV excess using P2G` (more details in the [[strategies]] section). Some background research on the parameters of power to gas can be found below as well as in this [node source analysis](https://github.com/quintel/etdataset-public/blob/master/nodes_source_analyses/energy/energy_flexibility_p2g_electricity.converter.xlsx). The produced hydrogen is fed into the gas network, see [here](https://github.com/quintel/etmoses/wiki/Gas-network#production-of-gas-by-various-stakeholders-including-possible-benefits) for more details.

Most of the P2G specifications are based on two good overview studies ([DNV KEMA (2013)](http://www.dnv.com/binaries/dnv%20kema%20%282013%29%20-%20systems%20analyses%20power%20to%20gas%20-%20technology%20review_tcm4-567461.pdf) and [Smolenka (2011)](http://www.now-gmbh.de/fileadmin/user_upload/RE_Publikationen_NEU_2013/Publikationen_NIP/NOW-Studie-Wasserelektrolyse-2011.pdf))

P2G systems come in many different sizes, each having their own specific application. For now, we decided to implement only one size of system. The first decision to make is if we are adding a methanisation step. This only makes sense if there is a source of CO<sub>2</sub> available which in the Netherlands is only the case in industrial areas (e.g. the Maasvlakte and the Eemshaven). For the testing grounds such source might not be available and @ChaelKruip and I decided not to add the methanisation step.

Next, two technologies are commercially available: alkaline electrolysis and Proton Exchange Membrane (PEM) electrolysis. By comparing paragraph 2.2.2 and 2.3.3 of Smolinka (2011), I concluded that PEM systems are more suitable for our application (i.e. converting excess electricity from RES-E peaks into gas) as PEM systems can deal with loads between 0 - 100 % of their peak load, while alkaline systems are limited to 40 - 100 % of their peak load.

Finally we found the [Siemens Silyzer 100](http://www.industry.siemens.com/topics/global/en/pem-electrolyzer/silyzer/silyzer-systems/Pages/silyzer-systeme1105-9496.aspx), a commercially available system that is capable of producing up to 4 kg of H<sub>2</sub> per hour (i.e. 45 Nm<sup>3</sup> / hour). This system is quite close to Scenario A in Table 5-3 from Smolinka (2011) and I think this is good source for the attributes of the P2G technology in the ETM. I will verify these numbers with Siemens.

- input_capacity = 135 kW (calculated as 30 Nm<sup>3</sup> * 4.5 kWh / Nm<sup>3</sup>)
- conversion_efficiency = 4.5 kWh / Nm<sup>3</sup>)
- calorific_value_hydrogen = 3.54 kWh / Nm<sup>3</sup> (HHV)
- initial_investment = 323180 EUR (Table 5-3 and input_capacity)
- cost_of_installing = 32318 EUR (Table 5-3)
- technical_lifetime = 15 years (from Table 5-2, 10-20 years)
- availability = 0.91 (from DNV KEMA (2013)

(All tables mentioned are from Smolinka (2011).)

The conversion_efficiency of the system changes significantly with the produced H<sub>2</sub> volume (~ 30 %, see Figure 2-4 (Smolinka (2011)). We could consider implementing this relation int the ETM.

The 'cold start' time for such a PEM P2G system is less than 10 minutes. Since this is shorter than the time resolution of the testing grounds calculations, I would suggest to keep the conversion efficiency independent of the time that the P2G system runs.