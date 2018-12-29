## <img src="https://raw.githubusercontent.com/TheCre8r/WME-BackEnd-Data/master/images/fa-bed.svg" width="22">What is WME BackEnd Data?

WME BED is a userscript designed to reveal some hidden features associated with Places in the Waze Map Editor (WME).

Such features are:
* [Hidden External Providers](#hidden-external-providers)
* [Advertisement Pins (Ad Pins)](#advertisement-pins)
* [Gas Prices](#gas-prices)

More features are planned.

### Hidden External Providers

![External Providers](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/ep.png?raw=true)

These allow Waze to link to 3rd-party sources to allow extra features within the Waze app. Some have custom icons others do not. Feel free to create an [issue](https://github.com/TheCre8r/WME-BackEnd-Data/issues/new) for any you wish for me to add a custom icon for.

### Advertisement Pins
![Advertisement Pins](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/adpin.png?raw=true)

Advertisement Pins are may show in one of three colors.
* White is the most common is directly connected to the Waze venue. It will show up at the venue's entry/exit point. This is the best case situation.
* Red is the next most common. Red does not mean it is wrong, it just means you may want to have a second look at it. It is not linked to the Waze venue and may be or may not be in the wrong spot.
* Grey will happen occasionally. You may see this when there are duplicate places in WME.
* Blue is not very common, but it does happen. This is linked to a Google search result. You will usually see these when a pin is created outside of your scope within WME.

### Gas Prices
![Gas Prices](https://github.com/TheCre8r/WME-BackEnd-Data/blob/master/images/gas.png?raw=true)

Gas prices will only show for gas stations. Some gas stations will show N/A if the gas prices have never been updated.
