# Setup guide

1. Create a Google Form with required fields: Full Name (short answer), Email Address (short answer with email validation), Select Your Course (dropdown: Data Analytics, Cybersecurity, AI Automation), Experience Level (Beginner, Intermediate, Advanced).
2. Link responses to a private Google Sheets spreadsheet. Ensure headers A1:E1 are Timestamp, Full Name, Email Address, Select Your Course, Experience Level, in that order.
3. Create a Make.com scenario and import `workflows/enrollflow-blueprint.json`. The published copy intentionally omits connection IDs and the private spreadsheet ID.
4. Open Watch New Rows, select your own Google connection, spreadsheet and response sheet. Check headers and limit 10. Select From now on before submitting fresh tests.
5. Reconnect all three Gmail modules using a dedicated account. Verify recipient and name/experience mappings and each route filter. Save.
6. With scheduling off, submit one fresh test per course using your own email. Run once and check that only the matching message arrives.
7. Restrict spreadsheet access and disable public response summaries. Add a privacy/demo notice. Consider verified email collection and rate limits before broader publication; changing form fields may require remapping.
8. Set a 60-minute schedule if credits permit. Activate and test without Run once. Review execution history regularly.

Never publish actual registration records, credentials or unredacted screenshots. The sanitised file is valid JSON but its import behaviour has not been tested; if Make rejects it, rebuild the modules using this guide.
