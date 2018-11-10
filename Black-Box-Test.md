### Call Center Operation
*  **Create a new account**


<table border=0 cellpadding=0 cellspacing=0 width=671 style='border-collapse:
 collapse;table-layout:fixed;width:503pt'>
 <col width=75 style='mso-width-source:userset;mso-width-alt:2389;width:56pt'>
 <col width=163 style='mso-width-source:userset;mso-width-alt:5205;width:122pt'>
 <col width=185 style='mso-width-source:userset;mso-width-alt:5930;width:139pt'>
 <col width=161 style='mso-width-source:userset;mso-width-alt:5162;width:121pt'>
 <col width=87 style='width:65pt'>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl69 width=238 style='height:16.0pt;width:178pt'>Test
  Case ID</td>
  <td colspan=3 class=xl69 width=433 style='width:325pt'>1</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl69 style='height:16.0pt'>Feature to be
  tested:</td>
  <td colspan=3 class=xl69>Create a new account</td>
 </tr>
 <tr height=129 style='mso-height-source:userset;height:97.0pt'>
  <td colspan=2 height=129 class=xl69 style='height:97.0pt'>Critieria:</td>
  <td colspan=3 class=xl65 width=433 style='width:325pt'>The test is passed
  if:<br>
    1. User provide valid username, email and password<br>
    2.Create a new account successfully<br>
    Else:<br>
    Create a new account failed</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=4 height=21 class=xl69 style='height:16.0pt'>Test Cases</td>
  <td></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl66 style='height:16.0pt'>S/No.</td>
  <td class=xl66>Input</td>
  <td class=xl66>Expected Output</td>
  <td class=xl66>Actual Output</td>
  <td class=xl66>Pass/Fail</td>
 </tr>
 <tr height=109 style='mso-height-source:userset;height:82.0pt'>
  <td height=109 class=xl67 style='height:82.0pt'>1</td>
  <td class=xl65 width=163 style='width:122pt'>username': 'Kate',<br>
    <span style='mso-spacerun:yes'> </span>'email': 'kate@example.com',<br>
    <span style='mso-spacerun:yes'> </span>'password': 'thisisapassword',</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  successfully</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  successfully</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=96 style='mso-height-source:userset;height:72.0pt'>
  <td height=96 class=xl67 style='height:72.0pt'>2</td>
  <td class=xl65 width=163 style='width:122pt'>username': 'Kate',<br>
    'email': 'kate@example.com',<br>
    'password': '1',</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate Password too short.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate Password too short.</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=95 style='mso-height-source:userset;height:71.0pt'>
  <td height=95 class=xl67 style='height:71.0pt'>3</td>
  <td class=xl65 width=163 style='width:122pt'>username': 'Kate',<br>
    'email': 'kate@example.com',<br>
    <span style='mso-spacerun:yes'> </span>'password': '',</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate Password is null.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate Password is null.</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=105 style='mso-height-source:userset;height:79.0pt'>
  <td height=105 class=xl67 style='height:79.0pt'>4</td>
  <td class=xl65 width=163 style='width:122pt'>username': 'foo'*30,<br>
    'email': 'foobarbaz@example.com',<br>
    'password': 'foobar'</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate Username is too long.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate Username is too long.</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=103 style='mso-height-source:userset;height:77.0pt'>
  <td height=103 class=xl67 style='height:77.0pt'>5</td>
  <td class=xl65 width=163 style='width:122pt'>username': '',<br>
    <span style='mso-spacerun:yes'> </span>'email':
  'foobarbaz@example.com',<br>
    'password': 'foobar'</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate Username is null.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate Username is null.</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=117 style='mso-height-source:userset;height:88.0pt'>
  <td height=117 class=xl67 style='height:88.0pt'>6</td>
  <td class=xl65 width=163 style='width:122pt'>username': 'testuser',<br>
    'email': 'user@example.com',<br>
    'password': 'testuser'</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate the Username is preexisting.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate the Username is preexisting.</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=135 style='mso-height-source:userset;height:101.0pt'>
  <td height=135 class=xl67 style='height:101.0pt'>7</td>
  <td class=xl68 width=163 style='width:122pt'><span
  style='mso-spacerun:yes'> </span>'username': 'testuser2',<br>
    'email': 'test@example.com',<br>
    <span style='mso-spacerun:yes'> </span>'password': 'testuser'</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate the email is preexisting.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate the email is preexisting.</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=113 style='height:85.0pt'>
  <td height=113 class=xl67 style='height:85.0pt'>8</td>
  <td class=xl65 width=163 style='width:122pt'>username': 'foobarbaz',<br>
    'email':<span style='mso-spacerun:yes'>  </span>'testing',<br>
    'passsword': 'foobarbaz'</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate email is invalid.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate email is invalid.</td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=91 style='height:68.0pt'>
  <td height=91 class=xl67 style='height:68.0pt'>9</td>
  <td class=xl65 width=163 style='width:122pt'>username' : 'foobar',<br>
    'email': '',<br>
    'password': 'foobarbaz'</td>
  <td class=xl65 width=185 style='width:139pt'>Create a new account
  failed.<br>
    Message to indicate email is null.</td>
  <td class=xl65 width=161 style='width:121pt'>Create a new account
  failed.<br>
    Message to indicate email is null.</td>
  <td class=xl67>Pass</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=75 style='width:56pt'></td>
  <td width=163 style='width:122pt'></td>
  <td width=185 style='width:139pt'></td>
  <td width=161 style='width:121pt'></td>
  <td width=87 style='width:65pt'></td>
 </tr>
 <![endif]>
</table>




*  **Login**


<table border=0 cellpadding=0 cellspacing=0 width=671 style='border-collapse:
 collapse;table-layout:fixed;width:503pt'>
 <col width=75 style='mso-width-source:userset;mso-width-alt:2389;width:56pt'>
 <col width=163 style='mso-width-source:userset;mso-width-alt:5205;width:122pt'>
 <col width=185 style='mso-width-source:userset;mso-width-alt:5930;width:139pt'>
 <col width=161 style='mso-width-source:userset;mso-width-alt:5162;width:121pt'>
 <col width=87 style='width:65pt'>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl68 width=238 style='height:16.0pt;width:178pt'>Test
  Case ID</td>
  <td colspan=3 class=xl68 width=433 style='width:325pt'>2</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl68 style='height:16.0pt'>Feature to be
  tested:</td>
  <td colspan=3 class=xl68>Login</td>
 </tr>
 <tr height=92 style='mso-height-source:userset;height:69.0pt'>
  <td colspan=2 height=92 class=xl68 style='height:69.0pt'>Critieria:</td>
  <td colspan=3 class=xl67 width=433 style='width:325pt'>The test is passed
  if:<br>
    1. Username and password provided is stored in pair in database<br>
    2.Login successfully<br>
    Else:<br>
    Login failed</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=4 height=21 class=xl68 style='height:16.0pt'>Test Cases</td>
  <td></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl65 style='height:16.0pt'>S/No.</td>
  <td class=xl65>Input</td>
  <td class=xl65>Expected Output</td>
  <td class=xl65>Actual Output</td>
  <td class=xl65>Pass/Fail</td>
 </tr>
 <tr height=68 style='height:51.0pt'>
  <td height=68 class=xl66 style='height:51.0pt'>1</td>
  <td class=xl67 width=163 style='width:122pt'>&quot;username&quot;:
  'testuser',<br>
    &quot;password&quot;: 'testpassword',</td>
  <td class=xl66>Login successfully</td>
  <td class=xl68>Login successfully</td>
  <td class=xl66>Pass</td>
 </tr>
 <tr height=91 style='height:68.0pt'>
  <td height=91 class=xl66 style='height:68.0pt'>2</td>
  <td class=xl67 width=163 style='width:122pt'>&quot;username&quot;:
  'testuser',<br>
    &quot;password&quot;: 'PASSWORD',</td>
  <td class=xl67 width=185 style='width:139pt'>Login failed.<br>
    Message to indicate the password is wrong.</td>
  <td class=xl69 width=161 style='width:121pt'>Login failed.<br>
    Message to indicate the password is wrong.</td>
  <td class=xl66>Fail</td>
 </tr>
 <tr height=91 style='height:68.0pt'>
  <td height=91 class=xl66 style='height:68.0pt'>3</td>
  <td class=xl67 width=163 style='width:122pt'>&quot;username&quot;:
  'USERACCOUNT',<br>
    &quot;password&quot;: 'PASSWORD',</td>
  <td class=xl67 width=185 style='width:139pt'>Login failed.<br>
    Message to indicate the account does not exist.</td>
  <td class=xl69 width=161 style='width:121pt'>Login failed.<br>
    Message to indicate the account does not exist.</td>
  <td class=xl66>Fail</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=75 style='width:56pt'></td>
  <td width=163 style='width:122pt'></td>
  <td width=185 style='width:139pt'></td>
  <td width=161 style='width:121pt'></td>
  <td width=87 style='width:65pt'></td>
 </tr>
 <![endif]>
</table>

</div>

### Map Status Update

* **Filter Click**

<table border=0 cellpadding=0 cellspacing=0 width=671 style='border-collapse:
 collapse;table-layout:fixed;width:503pt'>
 <col width=75 style='mso-width-source:userset;mso-width-alt:2389;width:56pt'>
 <col width=163 style='mso-width-source:userset;mso-width-alt:5205;width:122pt'>
 <col width=185 style='mso-width-source:userset;mso-width-alt:5930;width:139pt'>
 <col width=161 style='mso-width-source:userset;mso-width-alt:5162;width:121pt'>
 <col width=87 style='width:65pt'>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 width=238 style='height:16.0pt;width:178pt'>Test
  Case ID</td>
  <td colspan=3 class=xl65 width=433 style='width:325pt'>3</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 style='height:16.0pt'>Feature to be
  tested:</td>
  <td colspan=3 class=xl65>Login</td>
 </tr>
 <tr height=116 style='mso-height-source:userset;height:87.0pt'>
  <td colspan=2 height=116 class=xl65 style='height:87.0pt'>Critieria:</td>
  <td colspan=3 class=xl67 width=433 style='width:325pt'>The test is passed
  if:<br>
    1. User select a specific filter<br>
    2. Filtered crisis is shown on the map successfully<br>
    Else:<br>
    Filtered crisis is not shown on the map</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=4 height=21 class=xl65 style='height:16.0pt'>Test Cases</td>
  <td></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl66 style='height:16.0pt'>S/No.</td>
  <td class=xl66>Input</td>
  <td class=xl66>Expected Output</td>
  <td class=xl66>Actual Output</td>
  <td class=xl66>Pass/Fail</td>
 </tr>
 <tr height=44 style='mso-height-source:userset;height:33.0pt'>
  <td height=44 class=xl65 style='height:33.0pt'>1</td>
  <td class=xl68>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>Fire</span></td>
  <td class=xl69 width=185 style='width:139pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>The Map displays Fire
  incident type icon on map and summary of incidents on side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'>
  <div dir=ltr><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  The Map displays Fire incident type icon on map and summary of incidents on
  side panel</span></td>
  <td class=xl66>Pass</td>
 </tr>
 <tr height=85 style='height:64.0pt'>
  <td height=85 class=xl65 style='height:64.0pt'>2</td>
  <td class=xl68><span style='white-space:pre-wrap'>Gas Leak</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays Gas Leak incident type icon on map and summary of incidents on
  side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays Gas Leak incident type icon on map and summary of incidents on
  side panel</span></td>
  <td class=xl66>Pass</td>
 </tr>
 <tr height=85 style='height:64.0pt'>
  <td height=85 class=xl65 style='height:64.0pt'>3</td>
  <td class=xl68><span style='white-space:pre-wrap'>Disease</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays Disease incident type icon on map and summary of incidents on
  side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays Disease incident type icon on map and summary of incidents on
  side panel</span></td>
  <td class=xl66>Pass</td>
 </tr>
 <tr height=85 style='height:64.0pt'>
  <td height=85 class=xl65 style='height:64.0pt'>4</td>
  <td class=xl68><span style='white-space:pre-wrap'>Others</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays Other incident type icon on map and summary of incidents on side
  panel</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays Other incident type icon on map and summary of incidents on side
  panel</span></td>
  <td class=xl66>Pass</td>
 </tr>
 <tr height=85 style='height:64.0pt'>
  <td height=85 class=xl65 style='height:64.0pt'>5</td>
  <td class=xl68><span style='white-space:pre-wrap'>Temp</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays temperatures of various places in Singapore on the map</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays temperatures of various places in Singapore on the map</span></td>
  <td class=xl66>Pass</td>
 </tr>
 <tr height=107 style='height:80.0pt'>
  <td height=107 class=xl65 style='height:80.0pt'>6</td>
  <td class=xl68><span style='white-space:pre-wrap'>Bomb Shelter</span></td>
  <td class=xl70 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays Bomb Shelter type icon on map and Locations of each bomb shelter
  on side panel</span></td>
  <td class=xl70 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays Bomb Shelter type icon on map and Locations of each bomb shelter
  on side panel</span></td>
  <td class=xl66>Pass</td>
 </tr>
 <tr height=64 style='height:48.0pt'>
  <td height=64 class=xl65 style='height:48.0pt'>7</td>
  <td class=xl68><span style='white-space:pre-wrap'>PSI</div>
  </span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays PSI on 4 regions of Singapore on map</div>
  </span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays PSI on 4 regions of Singapore on map</span></div>
  </td>
  <td class=xl66>Pass</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=75 style='width:56pt'></td>
  <td width=163 style='width:122pt'></td>
  <td width=185 style='width:139pt'></td>
  <td width=161 style='width:121pt'></td>
  <td width=87 style='width:65pt'></td>
 </tr>
 <![endif]>
</table>

* **Click on icon**


<table border=0 cellpadding=0 cellspacing=0 width=671 style='border-collapse:
 collapse;table-layout:fixed;width:503pt'>
 <col width=75 style='mso-width-source:userset;mso-width-alt:2389;width:56pt'>
 <col width=163 style='mso-width-source:userset;mso-width-alt:5205;width:122pt'>
 <col width=185 style='mso-width-source:userset;mso-width-alt:5930;width:139pt'>
 <col width=161 style='mso-width-source:userset;mso-width-alt:5162;width:121pt'>
 <col width=87 style='width:65pt'>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 width=238 style='height:16.0pt;width:178pt'>Test
  Case ID</td>
  <td colspan=3 class=xl65 width=433 style='width:325pt'>4</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 style='height:16.0pt'>Feature to be
  tested:</td>
  <td colspan=3 class=xl65>Click Icons</td>
 </tr>
 <tr height=163 style='mso-height-source:userset;height:122.0pt'>
  <td colspan=2 height=163 class=xl65 style='height:122.0pt'>Critieria:</td>
  <td colspan=3 class=xl66 width=433 style='width:325pt'>The test is passed
  if:<br>
    1. User click on icons<br>
    2. Map displays the full message of the crisis<br>
    Else:<br>
    3. Map does not display the full message of the crisis<br>
    (In our 'Fire','Gas Leak', 'Disease','Others' are valid icons;<span
  style='mso-spacerun:yes'>  </span><br>
    'Temp', 'Bomb Shelter', 'PSI' icons will develop in the future)</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=4 height=21 class=xl65 style='height:16.0pt'>Test Cases</td>
  <td></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>S/No.</td>
  <td class=xl67>Input</td>
  <td class=xl67>Expected Output</td>
  <td class=xl67>Actual Output</td>
  <td class=xl67>Pass/Fail</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>1</td>
  <td class=xl68>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>Fire icon</span></td>
  <td class=xl69 width=185 style='width:139pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>The Map displays full
  information (Location, Description, Casualty, Status, Time, Current
  assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'>
  <div dir=ltr><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  The Map displays full information (Location, Description, Casualty, Status,
  Time, Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>2</td>
  <td class=xl68><span style='white-space:pre-wrap'>Gas Leak icon</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>3</td>
  <td class=xl68><span style='white-space:pre-wrap'>Disease icon</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>4</td>
  <td class=xl68><span style='white-space:pre-wrap'>Others icon</div>
  </span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</div>
  </span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></div>
  </td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=43 style='height:32.0pt'>
  <td height=43 class=xl66 width=75 style='height:32.0pt;width:56pt'>5</td>
  <td class=xl69 width=163 style='width:122pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>Temp</span></td>
  <td class=xl69 width=185 style='width:139pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>The Map displays is not
  modified</span></td>
  <td class=xl69 width=161 style='width:121pt'>
  <div dir=ltr><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  The Map displays is not modified</span></td>
  <td class=xl70 width=87 style='width:65pt'>Pass</td>
 </tr>
 <tr height=43 style='height:32.0pt'>
  <td height=43 class=xl66 width=75 style='height:32.0pt;width:56pt'>6</td>
  <td class=xl69 width=163 style='width:122pt'><span style='white-space:pre-wrap'>Bomb
  Shelter</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</span></td>
  <td class=xl70 width=87 style='width:65pt'>Pass</td>
 </tr>
 <tr height=43 style='height:32.0pt'>
  <td height=43 class=xl66 width=75 style='height:32.0pt;width:56pt'>7</td>
  <td class=xl69 width=163 style='width:122pt'><span style='white-space:pre-wrap'>PSI</div>
  </span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</div>
  </span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</span></div>
  </td>
  <td class=xl70 width=87 style='width:65pt'>Pass</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=75 style='width:56pt'></td>
  <td width=163 style='width:122pt'></td>
  <td width=185 style='width:139pt'></td>
  <td width=161 style='width:121pt'></td>
  <td width=87 style='width:65pt'></td>
 </tr>
 <![endif]>
</table>

* **Click Incident’s summary on left panel**


<table border=0 cellpadding=0 cellspacing=0 width=671 style='border-collapse:
 collapse;table-layout:fixed;width:503pt'>
 <col width=75 style='mso-width-source:userset;mso-width-alt:2389;width:56pt'>
 <col width=163 style='mso-width-source:userset;mso-width-alt:5205;width:122pt'>
 <col width=185 style='mso-width-source:userset;mso-width-alt:5930;width:139pt'>
 <col width=161 style='mso-width-source:userset;mso-width-alt:5162;width:121pt'>
 <col width=87 style='width:65pt'>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 width=238 style='height:16.0pt;width:178pt'>Test
  Case ID</td>
  <td colspan=3 class=xl65 width=433 style='width:325pt'>5</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 style='height:16.0pt'>Feature to be
  tested:</td>
  <td colspan=3 class=xl65>Click Incident’s summary on left panel<span
  style='mso-spacerun:yes'> </span></td>
 </tr>
 <tr height=160 style='mso-height-source:userset;height:120.0pt'>
  <td colspan=2 height=160 class=xl65 style='height:120.0pt'>Critieria:</td>
  <td colspan=3 class=xl66 width=433 style='width:325pt'>The test is passed
  if:<br>
    1. User click Incident’s summary on left panel <br>
    2. Map displays the full message of the crisis<br>
    Else:<br>
    3. Map does not display the full message of the crisis<br>
    (In our 'Fire','Gas Leak', 'Disease','Others' are valid icons;<span
  style='mso-spacerun:yes'>  </span><br>
    'Temp', 'Bomb Shelter', 'PSI' icons will develop in the future)</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=4 height=21 class=xl65 style='height:16.0pt'>Test Cases</td>
  <td></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>S/No.</td>
  <td class=xl67>Input</td>
  <td class=xl67>Expected Output</td>
  <td class=xl67>Actual Output</td>
  <td class=xl67>Pass/Fail</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>1</td>
  <td class=xl68>
  <div dir=ltr><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  Fire icon</span></td>
  <td class=xl69 width=185 style='width:139pt'>
  <div dir=ltr><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  The Map displays full information (Location, Description, Casualty, Status,
  Time, Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>The Map displays full
  information (Location, Description, Casualty, Status, Time, Current
  assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>2</td>
  <td class=xl68><span style='white-space:pre-wrap'>Gas Leak icon</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>3</td>
  <td class=xl68><span style='white-space:pre-wrap'>Disease icon</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=149 style='height:112.0pt'>
  <td height=149 class=xl65 style='height:112.0pt'>4</td>
  <td class=xl68><span style='white-space:pre-wrap'>Others icon</span></div>
  </td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</span></div>
  </td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays full information (Location, Description, Casualty, Status, Time,
  Current assistance, and name of reporter) of incident on side panel</div>
  </span></td>
  <td class=xl67>Pass</td>
 </tr>
 <tr height=43 style='height:32.0pt'>
  <td height=43 class=xl66 width=75 style='height:32.0pt;width:56pt'>5</td>
  <td class=xl69 width=163 style='width:122pt'>
  <div dir=ltr><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  Temp</span></td>
  <td class=xl69 width=185 style='width:139pt'>
  <div dir=ltr><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  The Map displays is not modified</span></td>
  <td class=xl69 width=161 style='width:121pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <div dir=ltr><span style='white-space:pre-wrap'>The Map displays is not
  modified</span></td>
  <td class=xl70 width=87 style='width:65pt'>Pass</td>
 </tr>
 <tr height=43 style='height:32.0pt'>
  <td height=43 class=xl66 width=75 style='height:32.0pt;width:56pt'>6</td>
  <td class=xl69 width=163 style='width:122pt'><span style='white-space:pre-wrap'>Bomb
  Shelter</span></td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</span></td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</span></td>
  <td class=xl70 width=87 style='width:65pt'>Pass</td>
 </tr>
 <tr height=43 style='height:32.0pt'>
  <td height=43 class=xl66 width=75 style='height:32.0pt;width:56pt'>7</td>
  <td class=xl69 width=163 style='width:122pt'><span style='white-space:pre-wrap'>PSI</span></div>
  </td>
  <td class=xl69 width=185 style='width:139pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</span></div>
  </td>
  <td class=xl69 width=161 style='width:121pt'><span style='white-space:pre-wrap'>The
  Map displays is not modified</div>
  </span></td>
  <td class=xl70 width=87 style='width:65pt'>Pass</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=75 style='width:56pt'></td>
  <td width=163 style='width:122pt'></td>
  <td width=185 style='width:139pt'></td>
  <td width=161 style='width:121pt'></td>
  <td width=87 style='width:65pt'></td>
 </tr>
 <![endif]>
</table>



### Infomation Dispatching Subsystem

