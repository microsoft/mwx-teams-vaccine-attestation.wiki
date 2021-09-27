- Deployment Guide
    - [Prerequisites](#prerequisites)
    - [Deployment Steps](#Deployment-Steps)
        - [Create a Team](#1-create-a-team)
        - [Add Power Apps to the Team](#2-add-power-apps-to-the-team)
        - [Import the Solution to Teams Dataverse](#3-import-the-solution-to-teams-dataverse)
        - [Configuration of app settings](#4-configuration-of-app-settings)
        - [Configuration of image storage](#5-configuration-of-image-storage)
    - [Troubleshooting](#6-troubleshooting)

- - -

# Prerequisites

To begin, you will need:

* An Office 365 subscription where you can create the following kinds of resources:  
  * Teams
  * Power Apps
* A team with the users who will be submitting attestations with this app. (You can add or remove team members later!)
* A copy of the Vaccine Attestation app GitHub repo (<https://github.com/microsoft/mwx-teams-vaccine-attestation>)

- - -

# Deployment Steps

## 1. Create a Team

It is highly recommended that a dedicated Team is created for the VaxApp. To create a Team, follow the guidance below.

1. Open [Teams](https://teams.microsoft.com)
2. Within Teams, select **Teams** from the side-rail.

![Select Teams](assets/Deploy-CreateATeam-1.png)

3. Select **Join or create a team**.

![Join or Create a Team](assets/Deploy-CreateATeam-2.png)

4. Select **Create team**.

![Create Team](assets/Deploy-CreateATeam-3.png)

5. From the **Create a team** splash screen, select **From scratch**. NOTE: You can use “From a group or team”, but for simplicity, this documentation will start from scratch.

![From scratch](assets/Deploy-CreateATeam-4.png)

6. From the **What kind of team will this be?** screen, select **Private**. NOTE: Private provides the owner of the Team will control over who will be able to access the VaxApp. This Team can be “Public” or “Org-wide” however, this should be determine by your governance.

![Provide Name and Description](assets/Deploy-CreateATeam-5.png)

7. Provide a **Team Name** and **Description**. Select **Create**.
Example:
**Team Name**: Vaccine Attestation
**Description**: A location for employees to submit their Vaccine Attestation.

![Provide Name and Description 2](assets/Deploy-CreateATeam-6.png)

![Creating the Team](assets/Deploy-CreateATeam-7.png)

8. Add members to Vaccine Attestation. Select **Add**.
NOTE: Add names, distribution list(s), or security group(s). You can always add/remove members later

![Add Members](assets/Deploy-CreateATeam-8.png)

9. Select **Close**.

![Close](assets/Deploy-CreateATeam-9.png)

10. Congratulations! Your Team is ready!

![Team is Ready](assets/Deploy-CreateATeam-10.png)

## 2. Add Power Apps to the Team

1. Within Teams, select **Apps** from the side-rail.

![Select apps](assets/Deploy-AddPowerAppsToATeam-1.png)

2. Within the search box, type: **Power Apps**.

3. Select **Power Apps**.

![Select Power Apps](assets/Deploy-AddPowerAppsToATeam-2.png)

4. Select the arrow next to **Add**, and select **Add to a team**.

![Add Power Apps to a Team](assets/Deploy-AddPowerAppsToATeam-3.png)

5. Verify that the team you created in Step 1 is selected. By default, Power Apps will be added to the default channel. You can change the channel but the following instructions will use the **General** channel. Select **Set up a tab**.

![Add to Channel](assets/Deploy-AddPowerAppsToATeam-4.png)

6. From the Power Apps splash screen, select **create an app in Power Apps**.

![Create an app in Power Apps](assets/Deploy-AddPowerAppsToATeam-5.png)

7. Enter a name for the Power App and select **Save**.
NOTE: if this is your first time using Power Apps in Teams, you will see a splash screen notifying you that Teams is “getting things ready”.
Example: **Vaccine Attestation**.

![Provide an App Name](assets/Deploy-AddPowerAppsToATeam-6.png)

8. Select **Save**.

![Save](assets/Deploy-AddPowerAppsToATeam-7.png)

9. Select **Publish to Teams**.

![Publish](assets/Deploy-AddPowerAppsToATeam-8.png)

10. Select **Next**.

![Next](assets/Deploy-AddPowerAppsToATeam-9.png)

11. Select the **+** next to the Channel for deployment and select **Save and close**.

![Save and Close](assets/Deploy-AddPowerAppsToATeam-10.png)

12. Select **Teams** in the side-rail.

![Select Teams](assets/Deploy-CreateATeam-1.png)

13. Congratulations! Within your channel, you have a Power App tab.

![Power App for Team Ready](assets/Deploy-AddPowerAppsToATeam-11.png)

## 3. Import the Solution to Teams Dataverse

1. Download the solution from the Vaccine Attestation repository here: [Microsoft Teams Vaccine Attestation](https://github.com/microsoft/mwx-teams-vaccine-attestation/blob/main/Solutions/Vaccine%20App_TeamsDataverse.zip)

2. From the side-rail, select **Power Apps**.
NOTE: if you do not see Power Apps in the side-rail, click on Apps and search for Power Apps. Click **Add** (or **Open** if previously added).

![Select Power Apps](assets/Deploy-ImportSolutionTeamsDataverse-1.png)

3. From the **Home** tab, select the Vaccine Attestation app created earlier.

![Select App](assets/Deploy-ImportSolutionTeamsDataverse-2.png)

4. From the **Build** tab, select the ellipses next to the app name and select **Open in Power Apps**.

![Open in Power Apps](assets/Deploy-ImportSolutionTeamsDataverse-3.png)

5. On the Power Apps->**Solutions** screen, select **Import**.

![Import](assets/Deploy-ImportSolutionTeamsDataverse-4.png)

6. From the Select a file pane, select **browse** and navigate to the location where you downloaded the solution in Step 1.

![Browse](assets/Deploy-ImportSolutionTeamsDataverse-5.png)

7. Select **Next**.

![Next](assets/Deploy-ImportSolutionTeamsDataverse-6.png)

8. On the **Import** pane, verify all items are selected and select **Import**.

![Importing 2](https://raw.githubusercontent.com/wiki/microsoft/mwx-teams-vaccine-attestation/assets/SolutionImport.png)

_* If there are other tables list be sure to uncheck and only import the 5 required for Vaccine Attestation app._

  * Attestation Status
  * Work Site
  * Attestation
  * Solution Settings
  * Useful links
  

9. When the Import is complete, go to Solutions and select the Common Data Services default Solution, where the imported tables will display.

10. Click **Publish All Customizations**. All custom Dataverse tables and a blank canvas application are available. Now, you can add the data to the application tables.

## 4. Configuration of app settings

The vaccine attestation app has several admin screens to manage app setting. In order to enable the admin section you must specify the object id of a Office 365 Group in the settings table. Members of this group will have admin permissions of the app and ability to update app tables. This is a manual process and must be done through the PowerApps app in Teams.

### Updating app admin group

1. Open **Teams** and select the Power Apps app
2. Select the **Build** tab > see all link
3. Select **Tables** > solution settings from the left navigation
4. Select the **edit data** button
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

## 5. Configuration-of-image-storage

The VaxApp supports storing of images in either the Teams Dataverse table or you can offload images to a SharePoint list to save storage space in the CDS database. 

To configure the VaxApp to use internal table storage within Teams Dataverse you need to update the set the following value to No with solution settings screen. 

![Enable CDS Storage](assets/cdsimagestorage.png)

If you want to configure SharePoint as your image storage respository set the following value to Yes and follow steps in the [Configure SharePoint Storage](https://github.com/microsoft/mwx-teams-vaccine-attestation/wiki/Configure-SharePoint-Storage)

![Enable SharePoint Storage](assets/sharepointstorage.png)


## 6. Troubleshooting