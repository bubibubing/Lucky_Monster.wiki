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

* **initCrisisLayers():**
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.12.31%20AM.png)
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.12.37%20AM.png)
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.12.46%20AM.png)
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.12.59%20AM.png)

<table border=0 cellpadding=0 cellspacing=0 width=584 style='border-collapse:
 collapse;table-layout:fixed;width:438pt'>
 <col width=87 style='width:65pt'>
 <col width=117 style='mso-width-source:userset;mso-width-alt:3754;width:88pt'>
 <col width=151 style='mso-width-source:userset;mso-width-alt:4821;width:113pt'>
 <col width=229 style='mso-width-source:userset;mso-width-alt:7338;width:172pt'>
 <tr height=29 style='height:22.0pt'>
  <td height=29 class=xl65 width=87 style='height:22.0pt;width:65pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>
  <meta charset=utf-8>
  No.</td>
  <td class=xl65 width=117 style='width:88pt;box-sizing: border-box;padding-bottom:
  6px;padding-top:6px'>Basis Path</td>
  <td class=xl65 width=151 style='width:113pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>Test Cases</td>
  <td class=xl65 width=229 style='width:172pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>Execution Path</td>
 </tr>
 <tr height=59 style='height:44.0pt'>
  <td height=59 class=xl66 width=87 style='height:44.0pt;width:65pt'>1</td>
  <td class=xl65 width=117 style='width:88pt'>1,2,3,7</td>
  <td class=xl65 width=151 style='width:113pt'><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  crisis.type = “Fire”</span></td>
  <td class=xl65 width=229 style='width:172pt'>1,2,3,7</td>
 </tr>
 <tr height=59 style='height:44.0pt'>
  <td height=59 class=xl66 width=87 style='height:44.0pt;width:65pt'>2</td>
  <td class=xl65 width=117 style='width:88pt'>1,2,4,7</td>
  <td class=xl65 width=151 style='width:113pt'><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  crisis.type = “Gas Leak”</span></td>
  <td class=xl65 width=229 style='width:172pt'>1,2,4,7</td>
 </tr>
 <tr height=59 style='height:44.0pt'>
  <td height=59 class=xl66 width=87 style='height:44.0pt;width:65pt'>3</td>
  <td class=xl65 width=117 style='width:88pt'>1,2,5,7</td>
  <td class=xl65 width=151 style='width:113pt'><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  crisis.type = “Disease”</span></span></td>
  <td class=xl65 width=229 style='width:172pt'>1,2,5,7</td>
 </tr>
 <tr height=59 style='height:44.0pt'>
  <td height=59 class=xl66 width=87 style='height:44.0pt;width:65pt'>4</td>
  <td class=xl65 width=117 style='width:88pt'>1,2,6,7</td>
  <td class=xl65 width=151 style='width:113pt'><span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  crisis.type = “Others”</span></td>
  <td class=xl65 width=229 style='width:172pt'>1,2,6,7</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=87 style='width:65pt'></td>
  <td width=117 style='width:88pt'></td>
  <td width=151 style='width:113pt'></td>
  <td width=229 style='width:172pt'></td>
 </tr>
 <![endif]>
</table>

* **onClickCheckbox1(index:number):**
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.20.52%20AM.png)
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.21.03%20AM.png)
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.21.08%20AM.png)

<table border=0 cellpadding=0 cellspacing=0 width=584 style='border-collapse:
 collapse;table-layout:fixed;width:438pt;box-sizing: border-box;border-spacing: 0px;
 font-variant-ligatures: normal;font-variant-caps: normal;orphans: 2;
 text-align:start;widows: 2;-webkit-text-stroke-width: 0px;text-decoration-style: initial;
 text-decoration-color: initial'>
 <col width=87 style='width:65pt'>
 <col width=117 style='mso-width-source:userset;mso-width-alt:3754;width:88pt'>
 <col width=151 style='mso-width-source:userset;mso-width-alt:4821;width:113pt'>
 <col width=229 style='mso-width-source:userset;mso-width-alt:7338;width:172pt'>
 <tr height=29 style='height:22.0pt;box-sizing: border-box'>
  <td height=29 class=xl65 width=87 style='height:22.0pt;width:65pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>No.</td>
  <td class=xl65 width=117 style='width:88pt;box-sizing: border-box;padding-bottom:
  6px;padding-top:6px'>Basis Path</td>
  <td class=xl65 width=151 style='width:113pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>Test Cases</td>
  <td class=xl65 width=229 style='width:172pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>Execution Path</td>
 </tr>
 <tr height=117 style='height:88.0pt'>
  <td height=117 class=xl66 width=87 style='height:88.0pt;width:65pt'>1</td>
  <td class=xl65 width=117 style='width:88pt'>1,2,3,5,8</td>
  <td class=xl65 width=151 style='width:113pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>this.checked_names1[index][1] = true and
  &lt;No incident&gt;</span></td>
  <td class=xl65 width=229 style='width:172pt'>1,2,3,5,8</td>
 </tr>
 <tr height=117 style='height:88.0pt'>
  <td height=117 class=xl66 width=87 style='height:88.0pt;width:65pt'>2</td>
  <td class=xl65 width=117 style='width:88pt'>1,4,3,5,8</td>
  <td class=xl65 width=151 style='width:113pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>this.checked_names1[index][1] = false and
  &lt;No incident&gt;</span></td>
  <td class=xl65 width=229 style='width:172pt'>1,4,3,5,8</td>
 </tr>
 <tr height=176 style='height:132.0pt'>
  <td height=176 class=xl66 width=87 style='height:132.0pt;width:65pt'>3</td>
  <td class=xl65 width=117 style='width:88pt'>1,2,3,5,6,7,8</td>
  <td class=xl65 width=151 style='width:113pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>this.checked_names1[index][1] = true and
  &lt;Exist checked incident&gt;</span></span></td>
  <td class=xl65 width=229 style='width:172pt'>1,2,3,5,6,7,8</td>
 </tr>
 <tr height=176 style='height:132.0pt'>
  <td height=176 class=xl66 width=87 style='height:132.0pt;width:65pt'>4</td>
  <td class=xl65 width=117 style='width:88pt'>1,4,3,5,6,8</td>
  <td class=xl65 width=151 style='width:113pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>this.checked_names1[index][1] = true and
  &lt;Exist unchecked indicent&gt;</span></td>
  <td class=xl65 width=229 style='width:172pt'>1,4,3,5,6,8</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=87 style='width:65pt'></td>
  <td width=117 style='width:88pt'></td>
  <td width=151 style='width:113pt'></td>
  <td width=229 style='width:172pt'></td>
 </tr>
 <![endif]>
</table>

* **onClickCheckbox2(index:number)**
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.21.21%20AM.png)
![](https://github.com/bubibubing/Lucky_Monster/blob/master/AnalysisModel/Screen%20Shot%202018-11-20%20at%2012.21.28%20AM.png)

<table border=0 cellpadding=0 cellspacing=0 width=584 style='border-collapse:
 collapse;table-layout:fixed;width:438pt;box-sizing: border-box;border-spacing: 0px;
 font-variant-ligatures: normal;font-variant-caps: normal;orphans: 2;
 text-align:start;widows: 2;-webkit-text-stroke-width: 0px;text-decoration-style: initial;
 text-decoration-color: initial'>
 <col width=87 style='width:65pt'>
 <col width=117 style='mso-width-source:userset;mso-width-alt:3754;width:88pt'>
 <col width=151 style='mso-width-source:userset;mso-width-alt:4821;width:113pt'>
 <col width=229 style='mso-width-source:userset;mso-width-alt:7338;width:172pt'>
 <tr height=29 style='height:22.0pt;box-sizing: border-box'>
  <td height=29 class=xl65 width=87 style='height:22.0pt;width:65pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>No.</td>
  <td class=xl65 width=117 style='width:88pt;box-sizing: border-box;padding-bottom:
  6px;padding-top:6px'>Basis Path</td>
  <td class=xl65 width=151 style='width:113pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>Test Cases</td>
  <td class=xl65 width=229 style='width:172pt;box-sizing: border-box;
  padding-bottom:6px;padding-top:6px'>Execution Path</td>
 </tr>
 <tr height=88 style='height:66.0pt'>
  <td height=88 class=xl66 width=87 style='height:66.0pt;width:65pt'>1</td>
  <td class=xl65 width=117 style='width:88pt'>1,2,3</td>
  <td class=xl65 width=151 style='width:113pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>this.checked_names2[index][1] = true</span></span></td>
  <td class=xl65 width=229 style='width:172pt'>1,2,3</td>
 </tr>
 <tr height=88 style='height:66.0pt'>
  <td height=88 class=xl66 width=87 style='height:66.0pt;width:65pt'>2</td>
  <td class=xl65 width=117 style='width:88pt'>1,4,3</td>
  <td class=xl65 width=151 style='width:113pt'>
  <meta charset=utf-8>
  <meta charset=utf-8>
  <span style='white-space:pre-wrap'>this.checked_names2[index][1] = false</span></td>
  <td class=xl65 width=229 style='width:172pt'>1,4,3</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=87 style='width:65pt'></td>
  <td width=117 style='width:88pt'></td>
  <td width=151 style='width:113pt'></td>
  <td width=229 style='width:172pt'></td>
 </tr>
 <![endif]>
</table>

