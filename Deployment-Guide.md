# Vaccine Attestation Teams Dataverse App Deployment Guide

# Prerequisites
To begin, you will need: 
* An Office 365 subscription where you can create the following kinds of resources:  
    * Teams
    * Power Apps
* A team with the users who will be submitting attestations with this app. (You can add or remove team members later!)
* A copy of the Vaccine Attestation app GitHub repo (https://github.com/microsoft/mwx-teams-vaccine-attestation)

- - -

# Deployment Steps

## 1. Create a Team
It is highly recommended that a dedicated Team is created for the VaxApp. To create a Team, follow the guidance below.
1. Open [Teams](https://teams.microsoft.com)
1. Within Teams, select Teams from the side-rail.





## Steps to deploy the new Teams Vaccine Attestation PowerApp  

1. Create a Team – Create a Team in Microsoft Teams: 
2. On the bottom, left side of the Teams application, select Join or create a team. 

![Create Team](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/CreateTeam.png)

Follow the steps to create a basic team from scratch.  

3. Determine if the team should be Private and only available to those invited, or Public and available to anyone inside the organization.  
4. Click the Create button.

![New Team](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/NewTeam.png)

Follow the instructions to Add members to the team. Now you’re ready to create your first application!

## [Create your first app in Teams](https://docs.microsoft.com/en-us/powerapps/teams/create-first-app)

1. Select create an app in Power Apps

![Create PowerApp](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/CreatePowerApp.png)

2. In the top right window, Save your application.  

![Save PowerApp](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/SavePowerApp.png)

3. Publish updates to Teams. Add the New Attestation App to the channel by clicking on the plus (+) icon as shown below.  

![Publish App Teams](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/PublishAppTeams.png)

![Save to Channel](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/SavetoChannel.png)

4. In the Teams tab, find the New Team and find the New Team Attestation App.
5. Download the solution from the Vaccine Attestation repo here: [Microsoft Teams Vaccine Attestation]() 

### Importing Solution to Teams Dataverse

1. Navigate to the PowerApps tab in Teams and select your New Team Attestation Application.
2. Select the elipses next to your team name, and Open in PowerApps. This will open PowerApps for only apps in your environment on the team selected, New Team.

![Select Environment](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/SelectEnvironment.png)

3. Browse to the location on your PC or OneDrive where you downloaded and saved the solution. Select the zip file and click Next, then Import when prompted.  

![Import solution artifacts](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/ImportSolutionArtifacts.png)

* If there are other tables list be sure to uncheck and only import the 6 required for Vaccine Attestation app. 

Note the importing solution progress information.

![Import solution progress](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/ImportingSolutionProgress.png)

When the Import is complete, go to Solutions and select the Common Data Services default Solution, where the imported tables will display.

4. Click Publish All Customizations. Now you have tables and a blank canvas application, so you can add the data to the application tables. 


## Configuration of app settings 

The vaccine attestation app has several admin screens to manage app setting. In order to enable the admin section you must specify the object id of a Office 365 Group in the settings table. Members of this group will have admin permissions of the app and ability to update app tables. This is a manual process and must be done through the PowerApps app in Teams. 

### Updating app admin group 

1. Open Teams and select the PowerApps app
2. Click on the build tab > see all link
3. Select Tables > solution settings from left nav
4. Click on the edit data button
5. Add the following entries in the first row 

Column Name | Value
----------- | -----
Name | Settings
AdminGroupGuid | GUID of O365 Group 

![Admin Group Settings](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/AdminGroup.png "Admin Group")

6. Exit Screen and return to application
7. Admin button now enabled for users within the O365 Group assigned 

![Admin enabled homescreen](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/adminenabledhome.png "Admin Homepage")

![Configure solution settings](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/adminhomepage.png "Admin Homepage")

### Configure solution settings

The configure solution settings screen allows you to enter text for each of the labels used to gather vaccine attestation data as well as the privacy statement. 

![Configure solution settings](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/adminappsettings.png "Solution Settings")

### Configure work location

The configure work location screen allows you to enter work locations for users. 

![Configure work locations](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/adminworklocations.png "Work locations")

### Configure attestation status

The configure attestation status screen allow you to configure values that are display on the attestation status selection. 

![Configure work locations](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/adminstatus.png "Attestation status")

### Configure useful links

The configure useful links screen allows you to setup a collection of useful links users can browse to for more information.  

![Configure work locations](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/adminusefullinks.png "Useful links")