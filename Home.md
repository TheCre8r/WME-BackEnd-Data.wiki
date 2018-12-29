## <img src="https://raw.githubusercontent.com/TheCre8r/WME-BackEnd-Data/master/images/fa-bed.svg" width="22">What is WME BackEnd Data?

WME BED is a userscript designed to reveal some hidden features associated with Places in the Waze Map Editor (WME).

Such features are:
* [Hidden External Providers](#hidden-external-providers)
* [Advertisement Pins (Ad Pins)](#advertisement-pins)
* [Gas Prices](#gas-prices)

Additional features are planned.

### Hidden External Providers

![External Providers](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/ep.png?raw=true)

Waze links to 3rd-party sources to access and share additional information within the Waze app. Some have custom icons, others do not. Please feel free to report an [issue](https://github.com/TheCre8r/WME-BackEnd-Data/issues/new) for any new external providers which need a custom icon. Please be sure to include a permalink (PL) of the venue requiring an icon.

### Advertisement Pins
![Advertisement Pins](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/adpin.png?raw=true)

Advertisement Pins are shown in the Waze app. These pins may be linked to a venue in WME, but are not editable by users. More information about advertisements in the Waze app is available [here](https://www.waze.com/brands).
There are two ways to view ad pins in WME. The first is by selecting a place in WME and if there is a corresponding ad pin it will show up. The second way is by pressing Search for Ads By Name button in the WME BED settings tab.

If there is an add associated to the venue, it will show in one of four colors.
* White is the most common and denotes that the ad pin is correctly connected to the Waze venue. It will appear at the venue's entry/exit point. This is the best case situation.
* Red is the next most common. Red means there is a high error probability.  The ad pin should be reviewed. It is not linked to a Waze venue and may be or may not be in the correct location.
* Grey is uncommon. This can appear when there are two different places adjacent to each other with the same name (ie. two Mobil gas stations on opposite corners) and the ad pin is closer to the one *without* the ad. (To verify, click on the other venue and the ad pin will turn white.)
* Blue is uncommon. This ad pin is linked to a Google search result. These will usually occur when an ad pin has been created outside of your current WME view.

### Gas Prices
![Gas Prices](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/gas.png?raw=true)

To view gas prices, click on the venue and press on the Gas Price Tab (denoted by a gas pump icon). Gas prices will only be shown on Gas Stations. If the gas prices have never been updated or marked unavailable by app user, the price will not be available and will simply show "N/A".