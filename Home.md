# How to install the library
## Getting the files
0. Clone the `altium-library` GitHub repository to a location of your choosing - preferably C:\Altium-library or D:\altium-library.

When new views are created for new component types (example: Adding the new Aluminium TH capacitors type), the DbLib file will be updated, and this will also overwrite your connection string location. Most updates like this are pushed from a library at D:\altium-library. Git is not always able to merge these changes automatically!

## Setting up the connection
0. Open `Celestial Library Database Connection.udl.txt` and replace the connection string with the one you were emailed, or the connection string for your own local database. See the main readme.
0. Remove the `.txt` extension from `Celestial Library Database Connection.udl.txt`. The file should now be named `Celestial Library Database Connection.udl`.
0. Open the udl-file by double-clicking it. It should open a new window like shown in the image below, obviously with your actual information. If you can not open this file but get an error, go to the [Error messages](#Error messages) section before proceeding to the next step.
   ![Data Link Properties][DataLinkProperties_img]  
0. Hit the *Test Connection* button to verify that the connection is working. If everything is set up correctly you should see a pop-up window with the message *Test connection succeeded*. At this moment you have got a successful connection to the database and can proceed with the next step. If the test connection did not succeeded, go to the [Error messages](#error-messages) section before proceeding to the next step.

[DataLinkProperties_img]:               https://raw.github.com/issus/altium-library/master/Wiki/DataLinkProperties.png "Data Link Properties"


## Adding the library to Altium Designer
0. Open `Celestial Library Database.DbLib`
0. Under *Use Data Link File* click on `Browse` and select the `*.udl` file created earlier and open it.  
   ![Browse data link file][BrowseDataLinkFile_img]  
   ![Select data link file][SelectDataLinkFile_img]  
0. Click on `Connect` to make the connection to the database. If it works correctly you will now see the database fields and tables. Now is also a good time to save the file.  
   ![Connect to database][ConnectToDatabase_img]  
   ![Database connected, showing table views and database fields][DatabaseConnectedTableAndFields_img]  
0. Make sure the file is saved and close it.
0. Open the libraries sidebar and click on `Libraries...` to view the installed libraries.  
   ![Libraries sidebar][LibrariesSidebar_img]  
0. Click on the `Install...` drop-down menu and click on `Install from file...`.  
   ![Install libraries from file][LibrariesInstallFromFile_img]  
0. Select `Database Libraries (*.DBLIB)` as file filter and open `Celestial Library Database.DbLib` from the GitHub repository cloned earlier.  
   ![Change libraries file filter][LibrariesChangeFileFilter_img]  
   ![Select the Celestial Database Library][LibrariesSelectCelestialDatabase_img]  
0. The *Available Libraries* window can now be closed and you will see that the libraries are now available in the libraries sidebar.
   ![Libraries sidebar with database libraries added][LibrariesSidebarWithDatabase_img]

[BrowseDataLinkFile_img]:               https://raw.github.com/issus/altium-library/master/Wiki/BrowseDataLinkFile.png "Browse data link file"
[SelectDataLinkFile_img]:               https://raw.github.com/issus/altium-library/master/Wiki/SelectDataLinkFile.png "Select data link file"
[ConnectToDatabase_img]:                https://raw.github.com/issus/altium-library/master/Wiki/ConnectToDatabase.png "Connect to database"
[DatabaseConnectedTableAndFields_img]:  https://raw.github.com/issus/altium-library/master/Wiki/DatabaseConnectedTableAndFields.png "Database connected, showing table views and database fields"
[LibrariesSidebar_img]:                 https://raw.github.com/issus/altium-library/master/Wiki/LibrariesSidebar.png "Libraries sidebar"
[LibrariesInstallFromFile_img]:         https://raw.github.com/issus/altium-library/master/Wiki/LibrariesInstallFromFile.png "Install libraries from file"
[LibrariesChangeFileFilter_img]:        https://raw.github.com/issus/altium-library/master/Wiki/LibrariesChangeFileFilter.png "Change libraries file filter"
[LibrariesSelectCelestialDatabase_img]: https://raw.github.com/issus/altium-library/master/Wiki/LibrariesSelectCelestialDatabase.png "Select the Celestial Database Library"
[LibrariesSidebarWithDatabase_img]:     https://raw.github.com/issus/altium-library/master/Wiki/LibrariesSidebarWithDatabase.png "Libraries sidebar with database libraries added"


## Error messages
### Provider cannot be found
![Provider cannot be found. Ensure that the provider has been installed properly.][ErrorProviderCannotBeFound_img]  
**Error cause:** The provider is wrongly specified or not installed.  
**Solution:** Install the Microsoft SQL Server 2012 Native Client. It can be found on [this](https://www.microsoft.com/en-us/download/details.aspx?id=29065) page (scroll all the way down to <u>**MICROSOFT SQL SERVER CONNECTIVITY FEATURE PACK COMPONENTS**</u> or search the page for `sqlncli.msi`).

### Named Pipes Provider
![Could not open a connection to SQL Server[53].][ErrorNamedPipesProvider_img]  
**Error cause:** The *Data Source* provided in the udl-file is not correct.  
**Solution:** Make sure the *Data Source* provided in the udl-file is correct and your IP has access to the database.

### Login failed
![Login failed for user ...][ErrorLoginFailed1_img]
![Connection failed with initialization error. Check name and authentication settings.][ErrorLoginFailed2_img]  
**Error cause:** The *User ID* and/or *Password* provided in the udl-file is are incorrect.  
**Solution:** Enter the right credentials in the udl-file.

### Common link failure
![Common link failure][ErrorCommonLinkFailure_img]  
**Error cause:** Altium Designer was kept inactive for more than half an hour and has disconnected from the database.  
**Solution:** Right click the library panel, and click Refresh Library.

Check the next component you place. At times an Altium bug will cause database parameters (including the footprint ref!) to not be added to the symbol. Just hit tab when placing the symbol, there should be parameters on the part.

[ErrorProviderCannotBeFound_img]:       https://raw.github.com/issus/altium-library/master/Wiki/ErrorProviderCannotBeFound.png "Microsoft Data Link: 'Provider cannot be found. Ensure that the provider has been installed properly.'"
[ErrorNamedPipesProvider_img]:          https://raw.github.com/issus/altium-library/master/Wiki/ErrorNamedPipesProvider.png "SQL Server Native Client Data Link Error: 'Named Pipes Provider: Could not open a connection to SQL Server[53].'"
[ErrorLoginFailed1_img]:                https://raw.github.com/issus/altium-library/master/Wiki/ErrorLoginFailed1.png "SQL Server Native Client Data Link Error: 'Login failed for user ...'"
[ErrorLoginFailed2_img]:                https://raw.github.com/issus/altium-library/master/Wiki/ErrorLoginFailed2.png "SQL Server Native Client Data Link: 'Connection failed with initialization error. Check name and authentication settings.'"
[ErrorCommonLinkFailure_img]:           https://raw.github.com/issus/altium-library/master/Wiki/ErrorCommonLinkFailure.png "Common link failure"




[comment]: # (For future wiki use, library filtering.)

[RefreshAllLibraris_img]:               https://raw.github.com/issus/altium-library/master/Wiki/RefreshAllLibraris.png "Refresh all libraries"
[LibrarySelectColumns_img]:             https://raw.github.com/issus/altium-library/master/Wiki/LibrarySelectColumns.png "Library select columns"
[SelectParameterColumnsAdd_img]:        https://raw.github.com/issus/altium-library/master/Wiki/SelectParameterColumnsAdd.png "Library add selected parameter columns"
[SelectParameterColumns_img]:           https://raw.github.com/issus/altium-library/master/Wiki/SelectParameterColumns.png "Library select parameter columns"
[LibrarySortByColumn_img]:              https://raw.github.com/issus/altium-library/master/Wiki/LibrarySortOnColumn.png "Library sort by column"
[LibraryDragFilterGroupColumn_img]:     https://raw.github.com/issus/altium-library/master/Wiki/LibraryDragFilterGroupColumn.png "Library add a column as filter group by dragging it"
[LibaryFilterGroupAdded_img]:           https://raw.github.com/issus/altium-library/master/Wiki/LibaryFilterGroupAdded.png "Library sidebar view with column added as filter group"
