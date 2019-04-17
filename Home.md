wiki
{| class="wikitable"
! Copy & Paste Excel-to-Wiki Converter
|-
| 
|-
| format header
|-
| result
|-
| {| {{table}}
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|'''Purpose:'''
|-
| | align="center" style="background:#f0f0f0;"|'''This set of tests is intended to check main functionality developed'''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| | align="center" style="background:#f0f0f0;"|''''''
|-
| |-
|-
| | Test Run Title e.g. Login validation||||||||"Android phone
|-
| |-
|-
| | Universal Windows Platform
|-
| |-
|-
| | iOS phone"||||||||||||
|-
| |-
|-
| | Requirement  ID||Sprint||"Test Case 
|-
| |-
|-
| | Ref"||Test Case Name||Descriptions||Search Parameters / Instructions||Checks||Expected Result||Actual Result||"Results
|-
| |-
|-
| | Pass/Fail"||Bug #
|-
| |-
|-
| | 1.00||1||TC.001||Valid Login credentials||GUI||"1.  Create valid account e.g. 
|-
| |-
|-
| | email: g00341964@gmit.ie
|-
| |-
|-
| | password: Aa123
|-
| |-
|-
| | 2.  Click Register button
|-
| |-
|-
| | 3.  Enter valid email in email field
|-
| |-
|-
| | 4.   Enter valid  password in ""Password"" field 
|-
| |-
|-
| | 5. Press ""Log in"" button.
|-
| |-
|-
| | "||Message validation||" Message displayed
|-
| |-
|-
| | ""You are logged in"""||" Message displayed
|-
| |-
|-
| | ""You are logged in"""||Pass||
|-
| |-
|-
| | 2.00||1||TC.002||Valid Login credentials||GUI||"1.  Create valid account e.g. 
|-
| |-
|-
| | email: g00341964@gmit.ie
|-
| |-
|-
| | password: Aa123
|-
| |-
|-
| | 2.  Click Register button
|-
| |-
|-
| | 3.  Enter invalid email in email field
|-
| |-
|-
| | 4.   Enter valid  password in ""Password"" field 
|-
| |-
|-
| | 5. Press ""Log in"" button.
|-
| |-
|-
| | "||Error message validation||"Error message displayed
|-
| |-
|-
| | ""Wrong login/password"""||"Error message displayed
|-
| |-
|-
| | ""Wrong login/password"""||Pass||
|-
| |-
|-
| | 3.00||1||TC.003||Valid Login credentials||GUI||"1.  Create valid account e.g. 
|-
| |-
|-
| | email: g00341964@gmit.ie
|-
| |-
|-
| | password: Admin9876*
|-
| |-
|-
| | 2.  Click Register button
|-
| |-
|-
| | 3.  Enter valid email in email field
|-
| |-
|-
| | 4.   Enter invalid  password in ""Password"" field 
|-
| |-
|-
| | 5. Press ""Log in"" button.
|-
| |-
|-
| | "||Error message validation||"Error message displayed
|-
| |-
|-
| | ""Wrong login/password"""||"Error message displayed
|-
| |-
|-
| | ""Wrong login/password"""||Pass||
|-
| |-
|-
| | 4.00||1||TC.004||Valid Login credentials||GUI||"1.  Create valid account e.g. 
|-
| |-
|-
| | email: g00341964@gmit.ie
|-
| |-
|-
| | password:Aa123
|-
| |-
|-
| | 2.  Click Register button
|-
| |-
|-
| | 3.  Enter valid email in email field
|-
| |-
|-
| | 4.   Leave  ""Password"" field  blank
|-
| |-
|-
| | 5. Press ""Log in"" button.
|-
| |-
|-
| | "||Error message validation||"Alert Error message displayed
|-
| |-
|-
| | ""Field can't be empty"""||"Alert Error message displayed
|-
| |-
|-
| | ""Field can't be empty"""||Pass||
|-
| |-
|-
| | 5.00||1||TC.005||Valid Login credentials||GUI||"1.  Create valid account e.g. 
|-
| |-
|-
| | email: g00341964@gmit.ie
|-
| |-
|-
| | password: Aa123
|-
| |-
|-
| | 2.  Click Register button
|-
| |-
|-
| | 3.   Leave  email field blank 
|-
| |-
|-
| | 4.   Enter valid   ""Password"" in password field  
|-
| |-
|-
| | 5. Press ""Log in"" button.
|-
| |-
|-
| | "||Error message validation||"Alert Error message displayed
|-
| |-
|-
| | ""Field can't be empty"""||"Alert Error message displayed
|-
| |-
|-
| | ""Field can't be empty"""||Pass||
|-
| |-
|-
| | 6.00||1||TC.006||Registration||GUI||"1. Click Register in button
|-
| |-
|-
| | 2. Enter username
|-
| |-
|-
| | 3. Enter email
|-
| |-
|-
| | 4. Enter password that has less than 4 characters/no upper case letter/no digits
|-
| |-
|-
| | "||Error message validation||Error message displayed "The password must contain 4-8 characters, at least 1 uppercase, 1 lower case letter, 1 numeric digit||Error message displayed "The password must contain 4-8 characters, at least 1 uppercase, 1 lower case letter, 1 numeric digit||Pass||
|-
| |-
|-
| | 7.00||||TC.007||Invalid Login credentials||GUI||"1.  Create valid account e.g. 
|-
| |-
|-
| | email: g00341964@gmit.ie
|-
| |-
|-
| | password: Aa123
|-
| |-
|-
| | 2.  Click Register button
|-
| |-
|-
| | 3.   Enter invalid email
|-
| |-
|-
| | 4.   Enter valid   ""Password"" in password field  
|-
| |-
|-
| | 5. Press ""Log in"" button.
|-
| |-
|-
| | 6. Enter valid email and password
|-
| |-
|-
| | 7.Press login again
|-
| |-
|-
| | "||Login validation||Successful login||"Error message displayed
|-
| |-
|-
| | ""Wrong login/password"""||Fail||"Defect No 1
|-
| |-
|-
| | Priority-High
|-
| |-
|-
| | Severity-High"
|-
| |-
|-
| | 8.00||1||TC.008||Invalid Login credentials||GUI||"1.  Create valid account e.g. 
|-
| |-
|-
| | email: g00341964@gmit.ie
|-
| |-
|-
| | password: Aa123
|-
| |-
|-
| | 2.  Click Register button
|-
| |-
|-
| | 3.   Enter valid email
|-
| |-
|-
| | 4.   Enter valid   ""Password"" in password field  
|-
| |-
|-
| | 5. Press ""Log in"" button."||Login validation||Successful login||Successful login||Pass||
|-
| |-
|-
| | 9.00||1||TC.009||Invalid Login credentials||GUI||"1. Go to body fat page
|-
| |-
|-
| | 2. Click dropdown box Gender F
|-
| |-
|-
| | "||Functionality||More entry fields are available||More entry fields are available||Pass||
|-
| |-
|-
| | 10.00||1||TC.010||||GUI||"1. Go to Measurements page
|-
| |-
|-
| | 2. Click add new measurement
|-
| |-
|-
| | 3. Fill in the forms on the next page
|-
| |-
|-
| | 4. Click save
|-
| |-
|-
| | 5. Go back to previous page"||Functionality||Info saved is displayed on the page||Info saved is displayed on the page only after app is restarted||Fail||"Defect No 2
|-
| |-
|-
| | Priority-High
|-
| |-
|-
| | Severity-High"
|-
| |-
|-
| | 11.00||1||TC.011||||GUI||"1. Go to body fat page
|-
| |-
|-
| | 2. Click dropdown box Gender M
|-
| |-
|-
| | 3. Enter 35 in field waist
|-
| |-
|-
| | 4. Enter 155 in field weight
|-
| |-
|-
| | 5. Click calculate
|-
| |-
|-
| | "||Functionality||Expected Result is 25||Actual Result is 25||Pass||
|-
| |-
|-
| | 12.00||1||TC.012||||GUI||"1. Go to Measurements page
|-
| |-
|-
| | 2. Click on any block on the left 
|-
| |-
|-
| | 3. Click delete
|-
| |-
|-
| | 
|-
| |-
|-
| | "||Functionality||Selected data is deleted||Selected data is deleted||Pass||
|-
| |-
|-
| | 13.00||1||TC.013||||GUI||"1. Go to Measurements page
|-
| |-
|-
| | 2. Click on any block on the left 
|-
| |-
|-
| | 3. Change any data
|-
| |-
|-
| | 4. Click save
|-
| |-
|-
| | 
|-
| |-
|-
| | "||Functionality||Selected data is updated||Selected data is updated||Pass||
|-
| |-
|-
| | 
|-
| |}
|}