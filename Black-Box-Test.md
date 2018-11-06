* 1. Create a new account

<table border=0 cellpadding=0 cellspacing=0 width=771 style='border-collapse:
 collapse;table-layout:fixed;width:579pt;orphans: 2;widows: 2;-webkit-text-stroke-width: 0px;
 text-decoration-style: initial;text-decoration-color: initial'>
 <col width=149 style='mso-width-source:userset;mso-width-alt:4778;width:112pt'>
 <col width=244 style='mso-width-source:userset;mso-width-alt:7808;width:183pt'>
 <col width=229 style='mso-width-source:userset;mso-width-alt:7338;width:172pt'>
 <col width=149 style='mso-width-source:userset;mso-width-alt:4778;width:112pt'>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl66 width=393 style='height:16.0pt;width:295pt'>Test
  Case ID</td>
  <td colspan=2 class=xl66 width=378 style='width:284pt'>1</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl66 style='height:16.0pt'>Feature to be
  tested:</td>
  <td colspan=2 class=xl66>Create a new account</td>
 </tr>
 <tr height=129 style='mso-height-source:userset;height:97.0pt'>
  <td colspan=2 height=129 class=xl66 style='height:97.0pt'>Critieria:</td>
  <td colspan=2 class=xl65 width=378 style='width:284pt'>The test is passed
  if:<br>
    1. User provide valid username, email and password<br>
    2.Create a new account successfully<br>
    Else:<br>
    Create a new account failed</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=4 height=21 class=xl66 style='height:16.0pt'>Test Cases</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>S/No.</td>
  <td class=xl67>Input</td>
  <td class=xl67>Expected Output</td>
  <td class=xl67>Pass/Fail</td>
 </tr>
 <tr height=109 style='mso-height-source:userset;height:82.0pt'>
  <td height=109 class=xl68 style='height:82.0pt'>1</td>
  <td class=xl65 width=244 style='width:183pt'>username': 'Kate',<br>
    <span style='mso-spacerun:yes'> </span>'email': 'kate@example.com',<br>
    <span style='mso-spacerun:yes'> </span>'password': 'thisisapassword',</td>
  <td class=xl68>Create a new account successfully</td>
  <td class=xl68>Pass</td>
 </tr>
 <tr height=96 style='mso-height-source:userset;height:72.0pt'>
  <td height=96 class=xl68 style='height:72.0pt'>2</td>
  <td class=xl65 width=244 style='width:183pt'>username': 'Kate',<br>
    'email': 'kate@example.com',<br>
    'password': '1',</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate Password too short.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=95 style='mso-height-source:userset;height:71.0pt'>
  <td height=95 class=xl68 style='height:71.0pt'>3</td>
  <td class=xl65 width=244 style='width:183pt'>username': 'Kate',<br>
    'email': 'kate@example.com',<br>
    <span style='mso-spacerun:yes'> </span>'password': '',</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate Password is null.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=105 style='mso-height-source:userset;height:79.0pt'>
  <td height=105 class=xl68 style='height:79.0pt'>4</td>
  <td class=xl65 width=244 style='width:183pt'>username': 'foo'*30,<br>
    'email': 'foobarbaz@example.com',<br>
    'password': 'foobar'</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate Username is too long.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=103 style='mso-height-source:userset;height:77.0pt'>
  <td height=103 class=xl68 style='height:77.0pt'>5</td>
  <td class=xl65 width=244 style='width:183pt'>username': '',<br>
    <span style='mso-spacerun:yes'> </span>'email':
  'foobarbaz@example.com',<br>
    'password': 'foobar'</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate Username is null.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=117 style='mso-height-source:userset;height:88.0pt'>
  <td height=117 class=xl68 style='height:88.0pt'>6</td>
  <td class=xl65 width=244 style='width:183pt'>username': 'testuser',<br>
    'email': 'user@example.com',<br>
    'password': 'testuser'</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate the Username is preexisting.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=135 style='mso-height-source:userset;height:101.0pt'>
  <td height=135 class=xl68 style='height:101.0pt'>7</td>
  <td class=xl69 width=244 style='width:183pt'><span
  style='mso-spacerun:yes'> </span>'username': 'testuser2',<br>
    'email': 'test@example.com',<br>
    <span style='mso-spacerun:yes'> </span>'password': 'testuser'</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate the email is preexisting.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=113 style='height:85.0pt'>
  <td height=113 class=xl68 style='height:85.0pt'>8</td>
  <td class=xl65 width=244 style='width:183pt'>username': 'foobarbaz',<br>
    'email':<span style='mso-spacerun:yes'>  </span>'testing',<br>
    'passsword': 'foobarbaz'</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate email is invalid.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=91 style='height:68.0pt'>
  <td height=91 class=xl68 style='height:68.0pt'>9</td>
  <td class=xl65 width=244 style='width:183pt'>username' : 'foobar',<br>
    'email': '',<br>
    'password': 'foobarbaz'</td>
  <td class=xl65 width=229 style='width:172pt'>Create a new account
  failed.<br>
    Message to indicate email is null.</td>
  <td class=xl68>Fail</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=149 style='width:112pt'></td>
  <td width=244 style='width:183pt'></td>
  <td width=229 style='width:172pt'></td>
  <td width=149 style='width:112pt'></td>
 </tr>
 <![endif]>
</table>

1.  Login

<div id="Login BBT_12581" align=center x:publishsource="Excel">
<meta charset=utf-8>
<meta charset=utf-8>

<table border=0 cellpadding=0 cellspacing=0 width=771 style='border-collapse:
 collapse;table-layout:fixed;width:579pt;orphans: 2;widows: 2;-webkit-text-stroke-width: 0px;
 text-decoration-style: initial;text-decoration-color: initial'>
 <col width=149 style='mso-width-source:userset;mso-width-alt:4778;width:112pt'>
 <col width=244 style='mso-width-source:userset;mso-width-alt:7808;width:183pt'>
 <col width=229 style='mso-width-source:userset;mso-width-alt:7338;width:172pt'>
 <col width=149 style='mso-width-source:userset;mso-width-alt:4778;width:112pt'>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 width=393 style='height:16.0pt;width:295pt'>Test
  Case ID</td>
  <td colspan=2 class=xl65 width=378 style='width:284pt'>2</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=2 height=21 class=xl65 style='height:16.0pt'>Feature to be
  tested:</td>
  <td colspan=2 class=xl65>Login</td>
 </tr>
 <tr height=92 style='mso-height-source:userset;height:69.0pt'>
  <td colspan=2 height=92 class=xl65 style='height:69.0pt'>Critieria:</td>
  <td colspan=2 class=xl66 width=378 style='width:284pt'>The test is passed
  if:<br>
    1. Username and password provided is stored in pair in database<br>
    2.Login successfully<br>
    Else:<br>
    Login failed</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td colspan=4 height=21 class=xl65 style='height:16.0pt'>Test Cases</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>S/No.</td>
  <td class=xl67>Input</td>
  <td class=xl67>Expected Output</td>
  <td class=xl67>Pass/Fail</td>
 </tr>
 <tr height=45 style='height:34.0pt'>
  <td height=45 class=xl68 style='height:34.0pt'>1</td>
  <td class=xl66 width=244 style='width:183pt'>&quot;username&quot;:
  'testuser',<br>
    &quot;password&quot;: 'testpassword',</td>
  <td class=xl68>Login successfully</td>
  <td class=xl68>Pass</td>
 </tr>
 <tr height=68 style='height:51.0pt'>
  <td height=68 class=xl68 style='height:51.0pt'>2</td>
  <td class=xl66 width=244 style='width:183pt'>&quot;username&quot;:
  'testuser',<br>
    &quot;password&quot;: 'PASSWORD',</td>
  <td class=xl66 width=229 style='width:172pt'>Login failed.<br>
    Message to indicate the password is wrong.</td>
  <td class=xl68>Fail</td>
 </tr>
 <tr height=68 style='height:51.0pt'>
  <td height=68 class=xl68 style='height:51.0pt'>3</td>
  <td class=xl66 width=244 style='width:183pt'>&quot;username&quot;:
  'USERACCOUNT',<br>
    &quot;password&quot;: 'PASSWORD',</td>
  <td class=xl66 width=229 style='width:172pt'>Login failed.<br>
    Message to indicate the account does not exist.</td>
  <td class=xl68>Fail</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=149 style='width:112pt'></td>
  <td width=244 style='width:183pt'></td>
  <td width=229 style='width:172pt'></td>
  <td width=149 style='width:112pt'></td>
 </tr>
 <![endif]>
</table>