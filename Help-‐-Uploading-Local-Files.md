# Formatting your Data
All files that get uploaded to the application must follow strict formatting guidelines:
- File must be an Excel (.xlsx), CSV, or TSV file.
- If the file is an Excel file, the sheet name that contains the eBook data must be titled “PA-Rights”
- Platform in top left (cell A1)
- Header row on row 3
  - First 8 headers must be, in order, Title, Publisher, Platform_YOP, Platform_eISBN, OCN, agreement_code, collection_name, and title_metadata_last_modified.
  - Following the first 8 columns, any number of institution names can follow.
- Columns Title, Platform_eISBN, and any institution name columns must have complete data for each entry in the file.
- CRKN eBook files must follow a naming convention of:
  - CRKN_EBookPARightsTracking_platform_YYYY_MM_DD_V.(extension)
  - Platform must be a unique identifier for each CRKN eBook file
- Local eBook files do not need to follow a standard naming convention.

# Manage Local Files
A common use case for the application could be users wanting to explore eBook data from their own eBook collection or their own institution. Users can upload their own eBook data files to the application, assuming the files meet the eBook data file format explained above. 

To upload their own local files, the user can navigate to the settings page and click on the “Upload Local Files” button in the top right corner. This option is also available in the “Manage Local Files” interface found at the bottom of the settings page. Once they select this option, a file explorer/finder will appear where they can select the file or files they would like to upload. 
The user will be notified when each file is processed or alerted of any errors.
> Remember, only Excel (xlsx), CSV, and TSV files are permitted, and they must satisfy the eBook data file format above to be accepted. 

To view the local files that have been uploaded to the application, the user can click on the “Manage Local Files” button on the settings page. On this page, they can view their locally uploaded files, remove any of these files, or upload more files.


# Manage Local Institutions
To allow for local files to be uploaded, the application allows users to input their own institution names to search within their locally uploaded files. The user can manage their local institutions by navigating to the settings page and clicking on the “Manage Local Institutions” button. There, users can view their locally added institutions, remove any institutions, and add new institutions. 

Users can also add new institutions via uploaded files. If the user tries to upload a file that contains a new institution in the header row (column “I” and over), the user will be asked if they would like to add the new institution(s) to their list of local institutions. If they select yes, the file will be uploaded and the new institution will be added and available for selection. If they select no, the file will not be uploaded.

The process to select a locally added institution as the application’s search institution is the same as any CRKN member institution. Navigate to the settings page and locate the “Select Institution” dropdown near the top of the search. Locally added institutions will appear at the top of the list for easy access and selection.
