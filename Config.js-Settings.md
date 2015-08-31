# App Parameters

Variable | Description
---- | ----
`appShortName` | Short name of the application. i.e `iReport`.
`appLongName` | Long name of the application. i.e `Cambridge iReport`.
`appVersion` | Version of the application. Should be the same version that's in `config.xml`.
`ReportTypes` | Defines the acceptable report types and used to determine what kind of ticket layout to show.
`Templates` | HTML for each page within the app.

# Address Related Paramters

Variable | Description
---- | ----
`devHost` | The protocol, host, and root path to your dev environment's webservices directory
`prodHost` | The protocol, host, and root path to your production environment's webservices directory
`host` | What server to point the app to, devHost or prodHost
`CreateUser` | Root path to the [`Create User`](https://github.com/cambridgeitd/iReport/wiki/Web-Services-Required-by-iReport#createuser) web service file.
`Login` | Root path to the [`Login`](https://github.com/cambridgeitd/iReport/wiki/Web-Services-Required-by-iReport#login) web service file.
`ClaimTicket` | Root path to the [`Claim Ticket`](https://github.com/cambridgeitd/iReport/wiki/Web-Services-Required-by-iReport#claimticket) web service file.
`SubmitTicket` | Root path to the [`Submit Ticket`](https://github.com/cambridgeitd/iReport/wiki/Web-Services-Required-by-iReport#submitticket) web service file.
`GetTicket` | Root path to the [`Get Ticket`](https://github.com/cambridgeitd/iReport/wiki/Web-Services-Required-by-iReport#gettickets) web service file.
`ValidateAddress` | Root path to the [`Validate Address`](https://github.com/cambridgeitd/iReport/wiki/Web-Services-Required-by-iReport#validateaddress) web service file.

# Ticket Related Parameters

Variable | Description
---- | ----
`ReportTypes` | Defines the acceptable report types and used to determine what kind of ticket layout to show.
`maxAccAttempts` | Maximum number of attempts to get an acceptably precise location on the user. Default `5`.
`bestLat` | Latitude to use when location can't be determined. Default `42.376768`.
`bestLon` | Longitude to use when location can't be determined. Default `-71.120967`.
`reqAccuracy` | required resolution before accepting a GPS location (unless maxAccAttempts is reached). Specified in meters. Default `40`.