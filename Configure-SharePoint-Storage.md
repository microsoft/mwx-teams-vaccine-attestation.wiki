- Configure SharePoint Storage Guide
    - [Overview](#Setup-and-configure-SharePoint-Storage)
        - [Import Flow](#1-Import-Flows)
        - [Create SP List and configure Flows](#2-Create-SharePoint-lists-for-storage-and-configure-flows)
        - [Update PowerApps SharePoint Connector](#3-Update-PowerApp-SharePoint-Connection)
# Setup and configure SharePoint Storage 

The VaxApp has the ability to offload images stored in Teams Dataverse table to SharePoint online. The setting to toggle the ability to use SharePoint Online vs Teams Dataverse storage is within the admin screen Configure Solution Settings. To enable the feature set value to Yes. 

![Enable SharePoint Storage](assets/sharepointstorage.png)

## 1. Import Flows

Download the 2 Flows located in the GitHub repo under solutions [Flows](https://github.com/microsoft/mwx-teams-vaccine-attestation/tree/main/Solutions)

1. Open Teams Dataverse to team where VaxApp was deployed and click on Build > See All

![Importing Flows](assets/importflows.png)

2. Select Cloud Flows

![Select Flows](assets/importflowspart2.png)

3. Click on import and browse to zip file

If you don't have existing SharePoint connection click on new connections create connection to SharePoint. Once connection is created return to screen and select refresh and select newly created connection. 

![Importing Flows](assets/importflowspart3.png)

4. Import the solution

## 2. Create SharePoint lists for storage and configure Flows

The solution contains 2 Flow. The CreateDropOffLibraryandFinalEmail is used to create lists within a SharePoint site to host the images. The second Flow VaccineDropOffFlow is used to move Flows and apply metadata. 

### Create SharePoint Lists with Flow

1. Create SharePoint Connection 

2. Select CreateDropOffLibraryandFinalEmail flow from the cloud Flows within Teams Dataverse 

![Select CreateDropOffLibraryandFinalEmail Flow](assets/cloudflows.png)

3. Click on the run button

![Run CreateDropOffLibraryandFinalEmail Flow](assets/rundoclibraryflow.png)

4. Enter in SharePoint URL for hosting the images for VaxApp

![Run CreateDropOffLibraryandFinalEmail Flow](assets/flowdoclibraryinput.png)

5. Click on run button

### Configure VaccineDropOffFlow

1. Create SharePoint Connection

2. Select VaccineDropOffFlow from the cloud Flows within Teams Dataverse

![Select VaccineDropOffFlow](assets/cloudflows.png)

3. Click on edit button

![Edit VaccineDropOffFlow](assets/editvaccindropoff.png)

4. Edit SharePoint Url and list on each of the SharePoint actions within the Flow
5. Use Drop Off Images List for list value in the following actions:
    
    * Get Items
    * Get Attachments
    * Get attachments content
    * Delete item
6. Use VaccineImagesLibrary for Folder Path in Create File actions

![Folder Path](assets/folderpath.png)

7. Use Vaccine Images Library for library name in Update File properties actions
8. Save Flow


## 3. Update PowerApp SharePoint Connection

1. Select VaxApp from with apps in Teams Dataverse

![Select App](assets/vaxapp.png)

2. Remove the SharePoint connection from the connections list within app

![Remove Connection](assets/vaxappsharepointconnection.png)

3. Click on add data and select SharePoint connector

![Add Connection](assets/addspoconnector.png)

4. Select SharePoint Url where you configured lists for hosting 

![Select  SharePoint site](assets/selectsiteconnector.png)

5. Select the Drop Off List library for the list of lists

![Select  SharePoint list](assets/spodropofflist.png)

6. Confirm there are no errors under the app checker, save and publish to Teams. 

![Confirm errors and publish](assets/appcheck.png)

