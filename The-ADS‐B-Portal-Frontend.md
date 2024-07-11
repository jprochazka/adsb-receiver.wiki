_**The ADS-B Portal Frontend is currently in development.**_

The ADS-B Portal is an Angular application meant to display data as well as allow administrators to manage the portal by interfacing with the ADS-B Portal API.

The ADS-B Portal is being developed as a separate application from the ADS-B Portal API. This means the portal is able to run on different hardware than that on which the API application resides if one so wishes. This gives users the ability to relocate the portal as long as the ADS-B Portal API endpoints are accessible to the Internet or the private network on which the portal resides.

> You can track development progress in the [portal](https://github.com/jprochazka/adsb-receiver/tree/portal) branch located in this repository. There is currently no automated installation script available for the portal. In order to test the portal, you will either need to set it up manually or run it in your favorite IDE along with an instance of the [ADS-B Portal API](https://github.com/jprochazka/adsb-receiver/wiki/The-ADS%E2%80%90B-Portal-API).

# Developers

The portal can be developed and debugged in your favorite IDE as long as it supports Angular development and has access to a running copy of the ADS-B Portal API. The following are instruction on how to set up the project in Visual Studio Code. Information on setting up a development environment on additional IDEs may be made available over time.

## Clone the Repository

Clone the repository and checkout the `portal` branch.

```
git clone https://github.com/jprochazka/adsb-receiver`
git checkout portal
```

## IDE Setup (Visual Studio Code)

Visual Studio Code can be downloaded free from [here](https://code.visualstudio.com/Download).