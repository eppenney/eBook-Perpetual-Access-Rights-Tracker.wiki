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
