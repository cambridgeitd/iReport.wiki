# Cambridge iReport

## About
Cambridge iReport is a mobile application by the City of Cambridge built on the [Apache Cordova](https://cordova.apache.org/) platform as a citizen-facing service request tool. Using the app, users can report issues such as potholes, graffiti, traffic sign or signal issues, and more, to the city. The application submits the report data to the city via a set of web services, which in turn can interface with various back-end work order systems.

If you would like to see Cambridge iReport in action, the application is available on the [App Store](https://itunes.apple.com/us/app/cambridge-ireport/id474609749?mt=8) and [Google Play](https://play.google.com/store/apps/details?id=com.phonegap.Cocv2&hl=en).


## Configuration
Configuration and customization of the application is a pretty simple and straightforward process:

1. Clone this repository to your development environment
2. Edit the Cordova configuration file `/www/config.xml` to suit your configuration. At minimum:
  * Set the `id` and `version` attributes of the root `<widget>` tag to something suitable for your organization
  * Set your application name in the `<name>` tag
  * Set your application description in the `<description>` tag
  * Set your contact information in the `<author>` tag
3. Implement the [web services required by iReport](https://github.com/cambridgeitd/iReport/wiki/Web-Services-Required-by-iReport). The language used for the web services is unimportant, so long as they accept data from and send data to iReport as specified.
4. Edit `/www/js/config.js` to match your implementation - refer to [config.js Settings](https://github.com/cambridgeitd/iReport/wiki/Config.js-Settings) for information on the settings contained in the file.
5. Add your desired platforms in the Cordova project, build, and release

## Questions?
If you have questions about customizing the app or run into a problem, feel free to file an issue or contact us at [appsadmin@cambridgema.gov](appsadmin@cambridgema.gov).