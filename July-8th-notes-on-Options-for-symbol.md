## Currently favoring a hybrid of Option 4 with ideas from Option 6.
### Option 4 - A hybrid of BIC reference numbers or common terms

`<span data-symbol="12322">ability</span>`

**OR**

`<span data-symbol="ability">ability</span>`

In discussion, using the BIC reference number as our **#Key number** (or Master numeric ID number) allows both common term references (precedent: CSS color values) as well as the ability to create a custom mapping table, which allows for the support of multiple symbol sets - all that is required is a mapping table against the common **#Key number**. 

I believe we are also in agreement that providing a full URL to the specific symbol is too heavy an author burden, and demands a lot of repeated (and thus redundant) code. Helper applications should be created in such a fashion as to take the **#Key number** or **common term** and "run with it" without the author providing a fully resolving URI.

#### Open questions
* How many 'common terms' should we support? 100? 250? 500? 1000? ([Bliss currently supports 5825 symbols](http://www.blissymbolics.org/index.php/resources) as of July 8, 2019)
* Where will the mapping table of common terms to Master ID Numbers be hosted?
* Who is responsible for the drafting and maintenance of that mapping table?
* How do we reference the Master ID Numbers in a document? (see Option 6 Ideas below)


***

## Option 6 - additional implementation - linking in metadata to a mapping file
* We need to continue to explore HOW we can reference the Master ID Numbers or an external or custom mapping file. 
* Suggestions include using `<link rel="personalization" scr="mymappingsfile.html>` or Schema.org's **[accessibilityFeature](https://schema.org/accessibilityFeature)** property (although we will need to create/request a new **[Accessibility term](https://www.w3.org/wiki/WebSchemas/Accessibility#Accessibility_terms_.28Version_2.0.29)** to meet our purpose). One advantage of using Schema.org's mechanism is that it supports Microdata, RDFa and JSON notation formats.
* John expressed wariness of using an XML format

***

## Example mapping file showing both "common terms" as well as an illustration of mapping to the Wordnet taxonomy.
(I selected 5 random terms for illustrative purposes only)
<table border=0 cellpadding=0 cellspacing=0 width=734 style='border-collapse:
 collapse;table-layout:fixed;width:549pt'>

 <tr height=100 style='height:75.15pt'>
  <td height=100 class=xl66 width=131 style='height:75.15pt;width:98pt'><b>Master Numeric ID</b> <br><font class="font0">(Will reference the <u>Bliss numbers taxonomy</u>
  ONLY)</font></td>
  <td class=xl66 width=131 style='width:98pt' valign="top"><b>Bliss Definition</b><br></td>
  <td class=xl66 width=143 style='width:107pt' valign="top"><b>Common Term</b> <font class="font0">(precedent:
  CSS named color values - i.e. &quot;red&quot; = &quot;#ff0000&quot;)</font></td>
  <td class=xl66 width=149 style='width:111pt' valign='top'><b>Custom Mapping to specific
  symbols taxonomy</b> <br>
    <font class="font0">(such as wordnet or other corpus)</font></td>
  <td class=xl72 width=180 style='width:135pt' valign='top'><a
  href="http://www.blissymbolics.org/index.php/resources" target="_parent"><span
  style='text-decoration:none'><font class="font10"><b>Rendered Symbol</b> </font><font
  class="font8">(defaults to the </font><font class="font9">Bliss set</font><font
  class="font7"> </font><font class="font8">unless there is a specific mapping
  file provided*)</font></span></a></td>
 </tr>
 <tr height=110 style='mso-height-source:userset;height:82.65pt'>
  <td height=110 class=xl69 style='height:82.65pt'>12322</td>
  <td class=xl70 width=131 style='width:98pt'>ability,capability,capacity,potential</td>
  <td class=xl69>ability</td>
  <td class=xl71><a
  href="http://wordnetweb.princeton.edu/perl/webwn?c=3&amp;sub=Change&amp;o2=&amp;o0=1&amp;o8=1&amp;o1=1&amp;o7=&amp;o5=1&amp;o9=&amp;o6=&amp;o3=&amp;o4=&amp;i=3&amp;h=01010000&amp;s=ability"
  target="_parent">{05207437}</a></td>
  <td height=110 class=xl67 width=180 style='height:82.65pt;width:135pt'><img src="http://john.foliot.ca/demos/images/image001.png" alt="Symbol for ability"></td>
 </tr>

 <tr height=101 style='mso-height-source:userset;height:75.8pt'>
  <td height=101 class=xl69 style='height:75.8pt'>12328</td>
  <td class=xl70 width=131 style='width:98pt'>accessory</td>
  <td class=xl69>accessory</td>
  <td class=xl71><a
  href="http://wordnetweb.princeton.edu/perl/webwn?c=3&amp;sub=Change&amp;o2=&amp;o0=1&amp;o8=1&amp;o1=&amp;o7=1&amp;o5=1&amp;o9=&amp;o6=&amp;o3=&amp;o4=&amp;i=-1&amp;h=00000&amp;s=accessory"
  target="_parent">{02674410}</a></td>
  <td height=101 class=xl67 width=180 style='height:75.8pt;width:135pt'><img src="http://john.foliot.ca/demos/images/image003.png" alt="Symbol for accessory"></td>
 </tr>

 <tr height=104 style='mso-height-source:userset;height:77.65pt'>
  <td height=104 class=xl69 style='height:77.65pt'>12340</td>
  <td class=xl70 width=131 style='width:98pt'>adolescence</td>
  <td class=xl69>adolescence</td>
  <td class=xl71><span style='font-variant-ligatures: normal;font-variant-caps: normal;
  orphans: 2;widows: 2;-webkit-text-stroke-width: 0px;text-decoration-style: initial;
  text-decoration-color: initial'><a
  href="http://wordnetweb.princeton.edu/perl/webwn?s=adolescence&amp;sub=Search+WordNet&amp;o2=&amp;o0=1&amp;o8=1&amp;o1=1&amp;o7=&amp;o5=1&amp;o9=&amp;o6=&amp;o3=1&amp;o4=&amp;h=01010000"
  target="_parent">{15172810}</a></span></td>
  <td height=104 class=xl67 width=180 style='height:77.65pt;width:135pt'><img src="http://john.foliot.ca/demos/images/image005.png" alt="Symbol for adolescence"></td>
 </tr>
 <tr height=99 style='mso-height-source:userset;height:74.5pt'>
  <td height=99 class=xl69 style='height:74.5pt'>12345</td>
  <td class=xl70 width=131 style='width:98pt'>advice, counsel, recommendation</td>
  <td class=xl69>advice</td>
  <td class=xl71><span style='font-variant-ligatures: normal;font-variant-caps: normal;
  orphans: 2;widows: 2;-webkit-text-stroke-width: 0px;text-decoration-style: initial;
  text-decoration-color: initial'><a
  href="http://wordnetweb.princeton.edu/perl/webwn?s=advice&amp;sub=Search+WordNet&amp;o2=&amp;o0=1&amp;o8=1&amp;o1=1&amp;o7=&amp;o5=1&amp;o9=&amp;o6=&amp;o3=1&amp;o4=&amp;h=00"
  target="_parent">{06684229}</a></span></td>
  <td height=99 class=xl67 width=180 style='height:74.5pt;width:135pt'><img src="http://john.foliot.ca/demos/images/image007.png" alt="Symbol for advice"></td>
 </tr>
 <tr height=128 style='mso-height-source:userset;height:95.8pt'>
  <td height=128 class=xl69 style='height:95.8pt'>12362</td>
  <td class=xl70 width=131 style='width:98pt'>alligator, crocodile</td>
  <td class=xl69>{none**}</td>
  <td class=xl71><a
  href="http://wordnetweb.princeton.edu/perl/webwn?s=alligator&amp;sub=Search+WordNet&amp;o2=&amp;o0=1&amp;o8=1&amp;o1=1&amp;o7=&amp;o5=1&amp;o9=&amp;o6=&amp;o3=1&amp;o4=&amp;h=0"
  target="_parent">{01701075}</a></td>
  <td height=128 class=xl67 width=180 style='height:95.8pt;width:135pt'><img src="http://john.foliot.ca/demos/images/image009.png" alt="Symbol for alligator"></td>
 </tr>
 <tr height=20 style='height:15.05pt'>
  <td colspan=5 height=20 class=xl73 width=734 style='height:15.05pt;
  width:549pt'>* How to map the external file is TBD - there are multiple
  options/proposals.</td>
 </tr>
 <tr height=40 style='mso-height-source:userset;height:30.05pt'>
  <td colspan=5 height=40 class=xl73 width=734 style='height:30.05pt;
  width:549pt'>** While the taxonomical term of 'alligator, crocodile' is part
  of the terms in Bliss, I am excluding it as being 'outside' of a Common list of 500 terms, for illustrative
  purposes only.</td>
 </tr>
</table>
