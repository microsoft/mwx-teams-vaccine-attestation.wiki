# Vaccine Attestation Teams Dataverse App Deployment Guide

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

Note the importing solution progress information.

![Import solution progress](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/ImportingSolutionProgress.png)

When the Import is complete, go to Solutions and select the Common Data Services default Solution, where the imported tables will display.

4. Click Publish All Customizations. Now you have tables and a blank canvas application, so you can add the data to the application tables. 


### Importing Vaccine Attestation Solution Settings

The solution settings for the vaccine attestation app are stored in the solution settings table. The labels can be customized with text used within your organization. [Sample data]() for the app can found on the GitHub site. 

1. Open Teams and select the PowerApps app
2. Click on the build tab > see all link
3. Select Tables > solution settings from left nav
4. Click on the edit data button

![Edit data](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/ImportSettingsData.png)

5. Copy the data from the sample [Excel spreadsheet]() and paste into the row. The name column must contain the value of settings. 

![Add data](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/AddData.png)

6. Once data is saved verify the data is loaded into the Vaccine Attestation application. 
