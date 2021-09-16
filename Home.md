

## Overview
Recently, [the President announced the COVID vaccination attestation mandate](https://www.whitehouse.gov/briefing-room/speeches-remarks/2021/09/09/remarks-by-president-biden-on-fighting-the-covid-19-pandemic-3/) for employers and the impact to the public sector and the private sector. This solution provides organizations with a PowerApp to deploy in response to the mandate.

![Screenshot of home screen](../../wiki/assets/home-screen-clean.png)

## Attestation Solutions
There are a few variations of the solution and different factors within your organization will drive what version to use.  These include, but not limited to:
*  Organization Size
*  Microsoft 365 Version
*  Power Platform Licensing

### Microsoft Dataverse for Teams
The **[Microsoft Dataverse for Teams](https://docs.microsoft.com/en-us/power-platform/admin/about-teams-environment)** solution is for organizations that have Microsoft 365 licensing.  Organizations can deploy it as is, or customize it to meet their requirements. Dataverse for Teams has a 2GB limit for environment (data) per team.  If you need more than 2GB of data, deploy to multiple teams or archive/remove previous attestations based on your organizations retention policy.

### Microsoft Dataverse ###
Organizations can upgrade the Microsoft Dataverse for Teams solution to the full **[Microsoft Dataverse](https://docs.microsoft.com/en-us/powerapps/maker/data-platform/data-platform-intro)**, if your organization has Power Platform user or app licensing.  The benefits of the Microsoft Dataverse includes environment (data) size limit of 4TB.

## Microsoft 365 Compatibility
Solution|Commercial|GCC|GCC High|GCC DoD
-|-|-|-|-
Microsoft Teams Dataverse|![Supported](../../wiki/assets/supported.png)|![Supported](../../wiki/assets/supported.png)|![Not Supported](../../wiki/assets/not-supported.png)|![Not Supported](../../wiki/assets/not-supported.png)
Microsoft Dataverse|![Supported](../../wiki/assets/supported.png)|![Supported](../../wiki/assets/supported.png)|![Not Supported](../../wiki/assets/supported.png)|![Not Supported](../../wiki/assets/supported.png)

## Solution Functionality
Users are able to: 
*  [Submit an attestation for themselves](https://github.com/microsoft/mwx-teams-vaccine-attestation/wikiteams-dataverse/submit-attestation).*  [Submit an attestation on behalf of another person](https://github.com/microsoft/mwx-teams-vaccine-attestation/wikiteams-dataverse/submit-attestation-on-behalf).
*  [View their attestation submissions](https://github.com/microsoft/mwx-teams-vaccine-attestation/wikiteams-dataverse/view-submissions)

Admins are able to:
*  [Export vaccine attestation data for reporting](https://github.com/microsoft/mwx-teams-vaccine-attestation/wikiteams-dataverse/exporting-attestation-data)


## Getting Help
If you you have difficulty installing the solution, have found a bug, or have general questions please submit an issue in the repository. We monitor all reported issues and attempt to respond in a timely manner.
