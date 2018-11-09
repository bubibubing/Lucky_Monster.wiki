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

### Infomation Dispatching Subsystem

