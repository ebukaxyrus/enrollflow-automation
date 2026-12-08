# Architecture

Google Forms writes responses to Google Sheets. Make.com module 1 (`google-sheets:watchRows`, v2) monitors Form Responses 1 with headers A1:E1 and limit 10. Module 3 (`builtin:BasicRouter`) branches to three Gmail modules (`google-email:sendAnEmail`, v4): 2 Data Analytics, 4 Cybersecurity, 5 AI Automation. Each uses an exact text equality filter on column D. All recipients use column C, with name from B and experience from E. Unknown course values match no route.

The export indicates non-instant execution. The hourly schedule is owner-reported, not encoded in the export. The shared copy removes account-specific connection IDs, connection labels, spreadsheet ID and module validation metadata. It also normalises the Data Analytics subject and two module labels. These edits do not modify the live scenario.
