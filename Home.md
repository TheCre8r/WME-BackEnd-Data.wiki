## <img src="https://raw.githubusercontent.com/TheCre8r/WME-BackEnd-Data/master/images/fa-bed.svg" width="22">What is WME BackEnd Data?

WME BED is a userscript designed to reveal some hidden features associated with Places in the Waze Map Editor (WME).

Such features are:
* [Hidden External Providers](#hidden-external-providers)
* [Advertisement Pins (Ad Pins)](#advertisement-pins)
* [Gas Prices](#gas-prices)

(Additional features to follow.)

### Hidden External Providers

![External Providers](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/ep.png?raw=true)

Waze links to 3rd-party sources to access and share additional information within the Waze app. Some have custom icons, others do not. Please feel free to report an [issue](https://github.com/TheCre8r/WME-BackEnd-Data/issues/new) for any new external providers which need a custom icon.

### Advertisement Pins
![Advertisement Pins](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/adpin.png?raw=true)

Advertisement Pins are .................... and show in one of four colors.
* White is the most common and denotes that the ad pin is correctly connected to the Waze venue. It will appear at the venue's entry/exit point. This is the best case situation.
* Red is the next most common. Red means there is a high error probability.  The ad pin should be reviewed. It is not linked to a Waze venue and may be or may not be in the correct location.
* Grey is uncommon. This can appear when there are two different places adjacent to each other with the same name (ie. two Mobil gas stations on opposite corners) and the ad pin is closer to the one *without* the ad. (To verify, click on the other venue and the ad pin will turn white.)
* Blue is uncommon. This ad pin is linked to a Google search result. These will usually occur when an ad pin has been created outside of your current WME view.

### Gas Prices
![Gas Prices](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/gas.png?raw=true)

Click on the Gas prices............ will be shown. (There will be "N/A" if the gas prices have never been updated.
