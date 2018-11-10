### Call Center Subsystem
* **validate(self,data)**

![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-08%20at%2011.51.24%20PM.png)
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/CMS%20UI%20-%20Page%208%20(1).png)
<table border=0 cellpadding=0 cellspacing=0 width=660 style='border-collapse:
 collapse;table-layout:fixed;width:495pt'>
 <col width=87 style='width:65pt'>
 <col width=117 style='mso-width-source:userset;mso-width-alt:3754;width:88pt'>
 <col width=231 style='mso-width-source:userset;mso-width-alt:7381;width:173pt'>
 <col width=225 style='mso-width-source:userset;mso-width-alt:7210;width:169pt'>
 <tr height=24 style='height:18.0pt'>
  <td height=24 class=xl63 width=87 style='height:18.0pt;width:65pt'>No.</td>
  <td class=xl64 width=117 style='width:88pt'>Basis Path</td>
  <td class=xl64 width=231 style='width:173pt'>Test Cases</td>
  <td class=xl64 width=225 style='width:169pt'>Execution Path</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl65 style='height:16.0pt'>1</td>
  <td class=xl65>1，3，7</td>
  <td class=xl65>“old_message” does not match</td>
  <td class=xl65>1，3，7</td>
 </tr>
 <tr height=45 style='height:34.0pt'>
  <td height=45 class=xl65 style='height:34.0pt'>2</td>
  <td class=xl65>1，2，4，7</td>
  <td class=xl66 width=231 style='width:173pt'>“old_message” matches,<br>
    “password1” != “password2”</td>
  <td class=xl65>1，2，4，7</td>
 </tr>
 <tr height=45 style='height:34.0pt'>
  <td height=45 class=xl65 style='height:34.0pt'>3</td>
  <td class=xl65>1，2，4，5，6</td>
  <td class=xl66 width=231 style='width:173pt'>“old_message” matches,<br>
    “password1” = “password2”</td>
  <td class=xl65>1，2，4，5，6</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=87 style='width:65pt'></td>
  <td width=117 style='width:88pt'></td>
  <td width=231 style='width:173pt'></td>
  <td width=225 style='width:169pt'></td>
 </tr>
 <![endif]>
</table>

</div>

* get_queryset(self):
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-08%20at%2011.51.38%20PM.png)

![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/CMS%20UI%20-%20Page%204.png)

<table border=0 cellpadding=0 cellspacing=0 width=660 style='border-collapse:
 collapse;table-layout:fixed;width:495pt'>
 <col width=87 style='width:65pt'>
 <col width=117 style='mso-width-source:userset;mso-width-alt:3754;width:88pt'>
 <col width=231 style='mso-width-source:userset;mso-width-alt:7381;width:173pt'>
 <col width=225 style='mso-width-source:userset;mso-width-alt:7210;width:169pt'>
 <tr height=24 style='height:18.0pt'>
  <td height=24 class=xl65 width=87 style='height:18.0pt;width:65pt'>No.</td>
  <td class=xl66 width=117 style='width:88pt'>Basis Path</td>
  <td class=xl66 width=231 style='width:173pt'>Test Cases</td>
  <td class=xl66 width=225 style='width:169pt'>Execution Path</td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>1</td>
  <td class=xl68>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>1, <font class="font6">2, 3</font><font
  class="font5">, 7</font></span></td>
  <td class=xl68>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>crisis.type = “Fire”</span></td>
  <td class=xl68>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>1, 2, 3, 7</span></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>2</td>
  <td class=xl68><span style='white-space:pre-wrap'>1, <font class="font6">2, 4</font><font
  class="font5">, 7</font></span></td>
  <td class=xl68><span style='white-space:pre-wrap'>crisis.type = “Gas Leak”</span></td>
  <td class=xl68><span style='white-space:pre-wrap'>1, 2, 4, 7</span></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>3</td>
  <td class=xl68><span style='white-space:pre-wrap'>1, <font class="font6">2, 5</font><font
  class="font5">, 7</font></span></td>
  <td class=xl68><span style='white-space:pre-wrap'>crisis.type = “Disease”</span></td>
  <td class=xl68><span style='white-space:pre-wrap'>1, 2, 5, 7</span></td>
 </tr>
 <tr height=21 style='height:16.0pt'>
  <td height=21 class=xl67 style='height:16.0pt'>4</td>
  <td class=xl68><span style='white-space:pre-wrap'>1, <font class="font6">2, 6</font><font
  class="font5">, 7</font></span></td>
  <td class=xl68><span style='white-space:pre-wrap'>crisis.type = “Others”</span></td>
  <td class=xl68><span style='white-space:pre-wrap'>1, 2, 6, 7</span></td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=87 style='width:65pt'></td>
  <td width=117 style='width:88pt'></td>
  <td width=231 style='width:173pt'></td>
  <td width=225 style='width:169pt'></td>
 </tr>
 <![endif]>
</table>

### Map Status Update

### Information Dispatch System
