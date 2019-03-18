# Database

## Table Surveys

Changed field OptionType to int use an Enum
* RadioButton: old value 'R' -> new value 0
* CheckBox: old value 'C' -> new value 1

Changed the length of Question to nvarchar(max)

Added RepeatDirection and RepeatColumns for Radiobuttons and Checkboxes

Added NumberOfRows for text answers

Added LastModifiedDate and ModifiedByUserID

Added Index to ModuleID (Foreign Key)

Added Index to ModuleID + ViewOrder

## Table SurveyOptions

Changed the length of OptionName to nvarchar(max)

Added a default value of 0 for Votes

Added CreatedDate, CreatedByUserID, LastModifiedDate and LastModifiedByUserID

Added index to SurveyID (Foreign Key)

Added index to SurveyID + ViewOrder

## Table SurveyResults

Added IPAddess field

Added TextAnswer field

Added Index to SurveyOptionID (Foreign Key)

Added anonymous pseudo User-GUID

## Stored Procedures Surveys

Added stored procedure Surveys_AddOrChange

Added stored procedure Surveys_CsvExport

Added stored procedure Surveys_HasVoted

Added stored procedure Surveys_Sort

Removed stored procedures because of change to DAL2 and combining Add and Update to one procedure
* AddSurvey
* DeleteSurvey
* GetSurvey
* GetSurveys
* UpdateSurvey

## Stored Procedures SurveyResult

Added stored procedure SurveyResults_Add

Added stored procedure SurveyResultData_Delete

Added stored procedure SurveyResults_GetAll

Added stored procedure SurveyResults_Get

Removed stored procedures because of change to DAL2 and combining Add and Update to one procedure
* AddSurveyResult
* AddSurveyResult_cookie
* DeleteSurveyResultData
* GetSurveyResultData

## Views

Added view vSurveys_CsvExport

