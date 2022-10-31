This relates to the issue [Does personalization semantics work as an ARIA module?](https://github.com/w3c/personalization-semantics/issues/54). Below are proposed approaches to use personalization semantics in content, with pros and cons for host languages, authors, and user agents. At the bottom is a direct comparison of the approaches by various characteristics.

## Options

* [RDFa](#1) 
* [HTML Microdata](#2)
* [ARIA-* Attributes](#3)
* **[AUI-* Attributes](#4) A change may be to have the same attributes without the prefex or will change the prefix - shortlist item **
* [Single Attribute](#5)
* [Single Attribute (alternative (CSS-style) notation)](#6) - was shortlist item  - removed from short list from tpac
* [Single Attribute for tokens  plus extra attribute for text (alternative (CSS-style) notation and extra attributes for text or when needed)](#6b) - was shortlist item  - removed from short list from tpac
* **NEW [3 attributes](#6c) - one for tokens, one for text, one for URI - similar too  above but without the css notation **
* [Value Pairs](#7)
* [Native Host language Features](#8) - long term preference 
* [JavaScript Object](#9)
* **[Dataset(s) (data-*)](#10) - shortlist item? removed from tpac **

Note that the [[Related-vocabularies]] page mentions [microformats](http://microformats.org/wiki/about) (which are distinct from microdata).

## <a name="1"></a>RDFa

Use [RDFa](https://www.w3.org/TR/rdfa-lite/) to attach personalization semantics to content. Requires a namespace URI which is proposed to be `https://www.w3.org/ns/aui/`.

Associated Issue [#53](https://github.com/w3c/personalization-semantics/issues/53)

Example: Action property in HTML using RDFa without prefix
```html
<html>
  <body vocab="https://www.w3.org/ns/aui/">
    <button property="action" content="undo">Revert</button>
  </body>
</html>
```

Example: Action property in HTML using RDFa with prefix
```html
<html>
  <body prefix="aui: https://www.w3.org/ns/aui/">
    <button property="aui:action" content="undo">Revert</button>
  </body>
</html>
```

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Does not require explicit support from host language, if they support RDFa.</li>
</ul>
</td>
<td>
<ul>
<li>Not supported if RDFa not supported by host language.</li>
<li>Weak multi platform support. Not well bound to the DOM and can not support simple implementations such as  CSS selectors or media queries.</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Well-defined integration with other vocabularies.</li>
<li>Allows rich relation expression.</li>
</ul>
</td>
<td>
<ul>
<li>Complex to author, requires several attributes to add a simple property.</li>
<li>Default subject is the page, more complex to annotate an element in the page.</li>

<li>Authors have a lot more attributes to fill in. This also adds to the likelyhood of errors.</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>May integrate easily with semantic indexing services such as search engines.</li>
</ul>
</td>
<td>
<ul>
<li>RDFa not processed in end-user agents.</li>
<li>Even simplistic processing requires looking at several attributes, and could be error-prone.</li>
<li>Namespace-aware processing (the correct way) is another layer of complexity in support, not generally available in end-user agents.</li>
</ul>
</td>
</tr>
<tr>
<th>Support for different fetures </th>
<td>
<ul>
<li>support sting terms and value pairs  eg: meta property="og:title" content="The Trouble with Bob"  - HTML only allows the content attribute on the meta element.  </li>
</ul>
</td>
<td>
<ul>
<li>Not sure how you can implement everything such as <img aui-symbol="http://blisssymbolics.org/refnumber/001" href="mysymb.bmp" > as value paires are only in meta data</li>
</ul>
</td>
</tr>
</tbody>
</table>

## <a name="2"></a>HTML Microdata

Use [HTML Microdata](https://www.w3.org/TR/microdata/) to attach personalization semantics to content. Requires a vocabulary identification URI which is proposed to be `https://www.w3.org/ns/aui/`.

Example: Action property in HTML using HTML Microdata
```html
<button itemscope itemtype="https://www.w3.org/ns/aui/" 
  itemprop="action" content="undo">Revert</button>
```

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Does not require explicit support from host language.</li>
</ul>
</td>
<td>
<ul>
<li>Only supported by HTML.</li>
<li>Weak multi-platform support. Not well bound to the DOM and can not support simple implementations such as  CSS selectors or media queries.</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Uses a potentially familiar language for custom semantic annotation. </li>
</ul>
</td>
<td>
<ul>
<li>Somewhat complex to implement, requires several attributes to attach a simple property.</li>

<li>Authors have a lot more attributes to fill in. This also adds to the likelyhood of errors.</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
</td>
<td>
<ul>
<li>Microdata currently not well supported.</li>
<li>Requires processing of several attributes.</li>
</ul>
</td>
</tr>
<tr>
<th>Support for different features</th>
<td>
<ul>
<li>more support sting terms and value pairs  </li>
</ul>
</td>
<td>
<ul>
<li>Not sure how you can implement everything such as <img aui-symbol="http://blisssymbolics.org/refnumber/001" href="mysymb.bmp" > may be complex for the author, name vlaue spairs follow stict alogithm see https://www.w3.org/TR/microdata/#values. Very limited solution space for tools and help. how to provide inline alteritive text?</li>
</ul>
</td>
</tr>
</tbody>
</table>

## <a name="3"></a>`aria-` Attributes

Apply properties to content with attributes whose name is the property name prefixed by "aria-". Requires approval from the ARIA Working Group to create these attributes. 

Associated Issue [54](https://github.com/w3c/personalization-semantics/issues/54)

Example: Undo action with aria attribute
```html
<button aria-action="undo">Revert</button>
```

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>No special support required if already supporting ARIA.</li>
</ul>
</td>
<td>
<ul>
<li>Not supported if ARIA in general not supported.</li>
<li>Not an available option if the ARIA WG does not accept the vocabulary as part of ARIA.</li>
<li>ARIA WG is unlikely to accept anything that is not part of their current direction including mapping the the accessibility API of the operating system and not changing the interface. They may accept compatible parts such as additional landmark roles. </li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Relatively simple to author, one attribute per property.</li>
<li>Authors interested in accessibility may already be familiar with ARIA.</li>

</ul>
</td>
<td>
<ul>
<li>Potential confusion with other ARIA features.</li>
<li>Authors have a lot more attributes to fill in. This also adds to the likelyhood of errors.</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>Only simple attribute recognition required.</li>
</ul>
</td>
<td>
<ul>
<li>Potential confusion handling attributes since aria- attributes generally trigger accessibility API mapping response.</li>
</ul>
</td>
</tr>
<th>Support for different fetures </th>
<td>
<ul>
<li>full support as we define it  </li>
</ul>
</td>
<td>
<ul>
<li>NA</li>
</ul>
</td>
</tr>
</tbody>
</table>

## <a name="4"></a>`aui-` Attributes

Apply properties to content with attributes whose name is the property name prefixed by "aui-". Requires approval from the Web Platform Working Group to create these attributes in HTML. 

Associated Issue [#33](https://github.com/w3c/personalization-semantics/issues/33) - I believe this Issue may be able to be closed.

Example: Undo action with aui attribute
```html
<button aui-action="undo">Revert</button>
```

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Straightforward to add attributes, or ignore unrecognized ones.</li>
<li>Attribute values are "cleaner" than the above option (no awkward semi-colon delimitation)</li>
<li>This will seem familiar to developers used to implementing aria-* style attributes</li>
<li>This will seem very familiar to angular developers (`<div ng-bind="..." />`)</li>
<li>Great for modern frameworks (react, angular, etc) in which the "template" is built in a JavaScript file where relevant data will be available</li>
</ul>
</td>
<td>
<ul>
<li>Requires explicit support from host language maintainer to add in a valid way and discusion with web platforms.</li>
<li>Requires negotiation with maintainers of each host language.</li>
<li>Attribute bloat</li>
<li>A lot of attributes to remember (although character delimited key/value pairs have the same problem only within the purpose attribute's value)</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Relatively simple to author, one attribute per property.</li>
<li>Less confusion with other attributes.</li>
</ul>
</td>
<td>
<ul>
<li>Another set of accessibility-specific prefixed attributes.</li>
<li>Authors have a lot more attributes to fill in. This also adds to the likelyhood of errors.</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>Only simple attribute recognition required.</li>
</ul>
</td>
<td>
<ul>
<li>Requires looking for a new class of attributes.</li>
</ul>
</td>
</tr>
</tbody>
</table>

## <a name="5"></a>Single Attribute

Apply all properties to content via values of a single new attribute, placeholder name `purpose`. In order to cram both properties and values into a single attribute value, property names and values would have to be concatenated, or the vocabulary rejiggered (directly or via mapping algorithm) to avoid use of values.

Example: Undo action in purpose attribute with concatenated value
```html
<button purpose="action-undo">Revert</button>
```

Example: Undo action in purpose attribute with came case value
```html
<button purpose="undoAction">Revert</button>
```

Example: Undo action in purpose attribute with valueless property as value
```html
<button purpose="undo">Revert</button>
```

Example: Undo action in purpose attribute with valueless property as value, and prefix
```html
<button purpose="aui-undo">Revert</button>
```

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Easier to support adding one attribute than many.</li>
<li>Less attribute namespace to be taken</li>
</ul>
</td>
<td>
<ul>
<li>Cramming both properties and values into an attribute value mean a more complex mapping from the vocabulary to language implementation.</li>
<li>Still requires negotiation of the new attribute.</li>
<li>Must be negotiated for each host language.</li>
<li>Can't support multiple properties on same element unless allowing token lists which is more complex to support.</li>
<li>On the surface this has less "attribute bloat" but it doesn't really offer any advantages over separating these out into their own attributes</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Maybe relatively easy to support a single attribute.</li>
</ul>
</td>
<td>
<ul>
<li>Large set of values required for the attribute could be difficult to remember.</li>
<li>Supporting multiple properties on the same element more difficult.</li>
<li>We have seen implemetions get confuced when an attribute is overoaded and they do it incorrectly (As happened with our first implementions).</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>Only one attribute to support.</li>
</ul>
</td>
<td>
<ul>
<li>Potentially more complicated attribute value parsing.</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>Only simple attribute recognition required.</li>
</ul>
</td>
<td>
<ul>
<li>Potential confusion handling attributes since aria- attributes generally trigger accessibility API mapping response.</li>
</ul>
</td>
</tr>
<th>Support for different features </th>
<td>
<ul>
<li>only supports some features </li>
</ul>
</td>
<td>
<ul>
<li>no idea how to support for text values. How to implement larger context such as symbol without making the model untestable</li>
</ul>
</td>
</tr>
</tbody>
</table>

## <a name="6"></a>Single Attribute <br>(alternative notation: CSS-Style declaration of key/value pairs) 

Apply all properties to content via values of a single new attribute, placeholder name `purpose`. 

To accommodate the different types of values (which can be one of "string value", "token" (from a fixed list), or "URI"), this ideas proposes to use notation similar to inline CSS. While a completely new idea, text strings would be enclosed in ('text string') as part of the proposed new notation, and urls would borrow from the same pattern as CSS: <code> url('path to file')</code>; in either instance with or without the single '.

Example: Undo action in purpose attribute with concatenated values
```html
<button purpose="action:undo; easylang:('Undo')">Return to the previous design</button>
```
Example: Form input(s)
```html
<input type="text" name="telnum" aria-required="true" 
purpose="field:password; moreinfo:url('PasswordFAQ.html'); 
symbol:url('images/helpicon.png'); importance:critical;"/>
```

Example: Link to more help (with alternative icon support)
```html
<a href="" purpose="destination:help; easylang:('Get Help'); 
messageimportance:critical; symbol:url('images/helpicon.png'); 
extrahelp:url('extrahelp.html');">Still having trouble?</button>
```



<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Easier to support adding one attribute than many.</li>
<li>Utilizing a selector allows elements to share configuration (an attribute approach would force a lot of repeating assuming multiple elements would require identical config)</li>
<li>No attribute bloat whatsoever</li>
</ul>
</td>
<td>
<ul>
<li>Cramming both properties and values into an attribute value mean a more complex mapping from the vocabulary to language implementation.</li>
<li>Still requires negotiation of the new attribute.</li>
<li>Must be negotiated for each host language.</li>
<li>Separation of markup and configuration</li>
<li>Requires a separate entity? (assuming this would be either within a special "tag" (like css in `<style />`), or a separate file all together</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Maybe relatively easy to support a single attribute.</li>
<li>Replicates common authoring pattern from CSS</li>
</ul>
</td>
<td>
<ul>
<li>Large set of values/value-pairs required for the attribute could be difficult to remember.</li>
<li>We have seen implemetions get confuced when an attribute is overoaded and they do it incorrectly (As happened with our first implementions). (unverified)</li>
<li>May be difficult to support in WYSIWYG editors (unverified)</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>Only one attribute to support.</li>
</ul>
</td>
<td>
<ul>
<li>Potentially more complicated attribute value parsing.</li>
<li>slow performance due to parsing. (unverified)</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>One simple? attribute recognition required.</li>

</ul>
</td>
<td>
<ul>
<li>attribute parsing required. not all implmentions may support this</li>
</li>
</ul>
</td>

</tbody>
</table>

## <a name="6b"></a>Single Attribute with extra attributes for text content <br>(alternative notation: CSS-Style declaration of key/value pairs) 

Apply all properties that give tokens to content via values of a single new attribute, placeholder name `purpose`. 

 purpose="simplification:critical; field:familyName"           easylang="Last name"
     

To accommodate the different types of values fromm  "token" (from a fixed list), or "URI"), this ideas proposes to use notation similar to inline CSS. Like  the idea above, and urls would borrow from the same pattern as CSS: <code> url('path to file')</code>; in either instance with or without the single '.

However, unlike the above option   string values may have a separate attribute

This has the advatage of making it easy to add a simple text or number free equivelent text. (a concern for the single attribute is that it is easy to make errors - This may be more of a problem for content authors with learning disabilities 

## <a name="6c"></a>3 attributes

3 attributes: Attribute for tokens, attribute for URIs and attribute for text 

Apply all properties that give tokens to content via values of a single new attribute, placeholder name `context`. 
All text is added in a second attribute placeholder name `easylang`. more then one entery can be seperated by a space
URIs are in a a third attribute placeholder name `refrences`.
 context="critical fieldFamilyName"    easylang="Last name" refrences="blis.org/1046236"
     
Issues: does it fit with all the bellow? Is it confusing and will make author errors

Tokens (from  https://raw.githack.com/w3c/personalization-semantics/value-list/vocabulary-list/index.html )

* 2.1.1 action
* 2.1.2.destination
* 2.1.3field
* 2.1.4simplification
* 2.1.5distraction
* 2.2.1.1Values for alternative content and content accessibility support
* 2.2.1.2Values for types of help
* Status (from Step Indicator Usage)
* 2.3.2.1messageimportance

URI’s

* 2.1.6symbol
* 2.2.2.2.6moreinfo
* 2.2.2.2.7extrahelp
* 2.2.2.2.7.1Description
*  Steplocation – could we use href instied?  (from Step Indicator Usage)

Text
* 2.2.2.2.1literal
* 2.2.2.2.2numerfree
* 2.2.2.2.4explain
* 2.2.2.2.5feedback 
* 2.2.2.2.3easylang
* 2.3.2.2messagefrom
* 2.3.2.3messagecontext
* 2.3.2.4messagetime (restricted)
*  Step  (from Step Indicator Usage) numeric

## <a name="7"></a>value pairs

Apply  properties to content via values of a value pairs , such as  clarificationType = "easylang", clarificationValue= "xyz "

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Easier to support adding two attributes than many.</li>
</ul>
</td>
<td>
<ul>

<li>Still requires negotiation of the new attribute.</li>
<li>Must be negotiated for each host language.</li>
<li>Can't support multiple properties on same element unless allowing token lists which is more complex to support.</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Relatively easy to support a pair of attributes.</li>
</ul>
</td>
<td>
<ul>
<li>More complex than single attribute.</li>
<li>May not be feasible to support multiple properties on the same element.</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>Only two attributes to support.</li>
</ul>
</td>
<td>
<ul>
<li>Potentially more complicated attribute value parsing (for example CSS selectors become more complex).</li>
</ul>
</td>
</tr>
<th>Support for different features. </th>
<td>
<ul>
<li></li>
</ul>
</td>
<td>
<ul>
<li>Only supports one value pair per element</li>
</ul>
</td>
</tr>
</tbody>
</table>

## <a name="8"></a>Native Host Language Features

Work with maintainers of host languages to add support for the personalization semantics vocabulary directly into the host language. Most simply this would involve creating attributes named for the personalization properties, but other approaches are possible.

Example: Undo action as native feature of button element in HTML
```html
<button type="undo">Revert</button>
```
We discussed having this as a long term goal and making an additional note on how the vocabulary could be supported in host languages. However we do not expect to achieve the full use-cases in the native hosts and we will need implementation before we go to groups like HTML. 

## <a name="9"></a> JavaScript Object
NOTE: This could be in JSON format as well (it'd look almost identical to the below code sample)

### Code sample

```html
{
  .foobar: {
    field: "password";
    moreinfo: url('PasswordFAQ.html'); 
    symbol: url('images/helpicon.png'); 
    importance: critical;
  }
}
```

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>All of the pros for the CSS-Style declaration of key/value pairs </li>
<li>Already in JavaScript which assumes would be the language consuming this anyway</li>
</ul>
</td>
<td>
<ul>
<li>All of the cons for the CSS-Style declaration of key/value pairs </li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Developers are familiar with JavaScript so they'd be comfortable with the syntax (although not all web devlopers are JavaScript devlopers) </li>
<li>Much longer/more to write  then the aui- multiple attribute</li>


</ul>
</td>
<td>
<ul>
<li>Not all web devlopers are JavaScript devlopers, and this is much harder / possible barrier for non Json/JavaScript  devlopers, unless it is set up genericly and these become phudo css class names. </li>

<li>For each menu item (such as the link to the home page, and the link to contact us page) the author needs to create a separate object with a separate name.  Much  more to write for authors  then any other option unless it has all been set up. If it has been set up there may also be errors where it is not set up correctly for this specific case. (We may/have used this for the user settings and prefrences but that is a very diffrent case). </li> </ul>
</tr>
<tr>
<th>User Agents</th>
<td>

</td>
<td>

</td>
</tr>

</tbody>
</table>


## <a name="10"></a> Data Set (data-* or data-aui-* attributes)

### Code sample

```html
<div
  data-aui-field="password"
  data-aui-moreinfo="PasswordFAQ.html"
  data-aui-symbol="images/helpicon.png"
  data-aui-importance="critical"
/>
```

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Modern frameworks all support passing data attributes through to the rendered html (react wouldn't throw any warnings)</li>
</ul>
</td>
<td>
<ul>
<li>All of the cons for the AUI attributes (aui-*)</li>
<li>What is the populer fraimworks change, so although this is populer now we do not know if it will be in the future</li>
<li> The data-* attributes is typicaly used to store custom data private to the  application. This is not private and not custom -  it seems to brake the data-* pardyme</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>This is a very common convention which means less push-back/resistance from developers implementing this</li>
</ul>
</td>
<td>
<li>longer/more to write  then the aui- multiple attribute</li>
<li>It is a common convention for some groups of developers but not for all, and not for less intence devlopers, who are our first implemetions, and we want to continue to meet them. </li>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>

</td>
<td>

</td>
</tr>

</tbody>
</table>


***

## New Example showing AUI-Attributes, Single AUI Attribute+microSyntax and 3 AUI Attributes

This is a contribed example of how a form might be marked up to allow for personalization.  Here we show different possible approaches.  With reference to the original form without any markup, the following examples all use the same personalization semantics:

* EasyLang: Replace Given name with "First name"
* EasyLang: Replace Surname with "Last name"
* EasyLang: Replace Revert with "Clear Information"
* EasyLang: Replace Submit with "Send Information"
* Symbols: provide link to a "discard" symbol
* Simplification: Set First/Last/Submit as Critical

Note: In the 3 attribute example 'aui' will still contain microSyntax for all other possible attributes, and only aui-numbersFree and aui-EasyLang are split out due to their potential complexity requiring multiple sentences.  In my example I do have EasyLang but didn't include aui-numbersFree but it would match the same pattern.

```html
    <h2>Original - No Personalization</h2>
    <form>
      <label for="first">Given name:</label>   
      <input type="text" id="given" name="givenname">   <br>
      <label for="last">Surname:</label>
      <input type="text" id="sur" name="surname">       <br>
      <input type="button" value="Revert">  
      <input type="submit" value="Submit">
    </form>


<h2>Individual Attributes</h2>
    <form>
      <label for="given" aui-simplification="critical" aui-easylang="First name" aui-field="givenName">Given name:</label>   
      <input type="text" id="given" name="givenname">   
        <br>
      <label for="sur" aui-simplification="critical" aui-easylang="Last name" aui-field="familyName">Surname name:</label>   
      <input type="text" id="sur" name="surname">       
        <br>
      <input type="button" value="Revert" aui-easylang="Clear Information" aui-symbol="http://blisssymbolics.org/refnumber/18043" aui-action="undo">  
      <input type="submit" value="Submit" aui-simplification="critical" aui-easylang="Send Information" aui-action="submit">
    </form>

<h2>1 Attribute + microSyntax (Without Quotes)</h2>
    <form>
      <label for="given" aui="simplification:critical; easylang:(First name); field:givenName">Given name:</label>   
      <input type="text" id="given" name="givenname">   
        <br>
      <label for="sur" aui="simplification:critical; easylang:(Last name); field:familyName">Surname:</label>
      <input type="text" id="sur" name="surname">       
        <br>
      <input type="button" value="Revert" aui="easylang:(Clear Information); symbol=url(http://blisssymbolics.org/refnumber/18043); action:(undo)">  
      <input type="submit" value="Submit" aui="simplification:critical; easylang=(Send Information); action:(submit)">
    </form>
    
<h2>1 Attribute + microSyntax (With Quotes)</h2>
     <form>
      <label for="given" aui="simplification:critical; easylang:('First name'); field:givenName">Given name:</label>   
      <input type="text" id="given" name="givenname">   
        <br>
      <label for="sur" aui="simplification:critical; easylang:('Last name'); field:familyName">Surname:</label>
      <input type="text" id="sur" name="surname">       
        <br>
      <input type="button" value="Revert" aui="easylang:('Clear Information'); aui-symbol=url('http://blisssymbolics.org/refnumber/18043'); action:('undo')">  
      <input type="submit" value="Submit" aui="simplification:critical; easylang=('Send Information'); action('submit')">
    </form>
 
<h2>3 Attributes</h2>
    <form>
      <label for="given" aui="simplification:critical; field:givenName" easylang="First name">Given name:</label>   
      <input type="text" id="given" name="givenname">   
        <br>
      <label for="sur" aui="simplification:critical; field:familyName" easylang="Last name">Surname:</label>
      <input type="text" id="sur" name="surname">       
        <br>
      <input type="button" value="Revert" aui="symbol:url('http://blisssymbolics.org/refnumber/18043'); action=undo" easylang="Clear Information">  
      <input type="submit" value="Submit" aui="simplification:critical; action:submit" easylang="Send Information">
    </form>
```

<h2>Overview</h2>
<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
<ul>
<li>Not asked to support an external vocabulary.</li>
</ul>
</td>
<td>
<ul>
<li>Large set of new features being asked to add.</li>
<li>Potential for token collision between personalization features and other existing or contemplated features.</li>
<li>Only supported on host languages which have negotiated this approach.</li>
</li>
</ul>
</td>
</tr>
<tr>
<th>Authors</th>
<td>
<ul>
<li>Not using features that seem ancillary to the main language.</li>
<li>Makes personalization more mainstream.</li>
<li>(CL?) Supports multiple properties on the same element</li>
</ul>
</td>
<td>
<ul>
<li>Potential confusion between personalization and other aspects of the host language.</li>
<li>Different host languages could support personalization in different ways, or even different subsets.</li>
<li>Personalization not available for host languages that haven't accepted this approach.</li>
</ul>
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
<ul>
<li>No need to process non-native features.</li>
</ul>
</td>
<td>
<ul>
<li>Increases expectation to have out-of-the-box support for personalization.</li>
</ul>
</td>
</tr>
<th>Support for different features </th>
<td>
<ul>
<li>support for negotiated features</li>
</ul>
</td>
<td>
<ul>
<li>many features are likly to not be supported</li>
</ul>
</td>
</tr>

</tbody>
</table>

## Overall Summary

The table below compares approaches by various characteristics. The comparison is over-simplified to allow a binary "yes / no" for each feature, to facilitate overall coverage grokking. Features are worded, sometimes awkwardly, to result in a positive outcome being the one that gets an X for the feature.

### Michaels table

<table>
	<thead>
		<tr>
			<th>Feature</th>
			<th>RDFa</th>
			<th>Microdata</th>
			<th>aria-</th>
			<th>aui-</th>
			<th>attribute</th>
					<th>attribute pair</th>
			<th>native</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th colspan="8">Authoring</th>
		</tr>
		<tr>
			<th>Easy to author</th>
			<td></td>
			<td></td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
					<td>x</td>
			<td>x</td>
		</tr>
		<tr>
			<th>No ambiguity between personalization and other features</th>
			<td>x</td>
			<td>x</td>
			<td></td>
			<td>x</td>
			<td>x</td>
					<td>x</td>
			<td>x</td>
		</tr>
	</tbody>
	<tbody>
		<tr>
			<th colspan="8">User Agents</th>
		</tr>
		<tr>
			<th>Easy for user agents to find properties</th>
			<td></td>
			<td></td>
			<td>x</td>
			<td>x</td>
			<td></td>
					<td>x</td>
			<td>x</td>
		</tr>
		<tr>
			<th>Simple parsing of values</th>
			<td></td>
			<td></td>
			<td>x</td>
			<td>x</td>
			<td></td>
					<td>x</td>
			<td>x</td>
		</tr>
		<tr>
			<th>Easy path to support via browser extensions</th>
			<td></td>
			<td></td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
					<td>x</td>
			<td>x</td>
		</tr>
	</tbody>
	<tbody>
		<tr>
			<th colspan="8">Host Languages</th>
		</tr>
		<tr>
			<th>Does not require special host language support</th>
			<td>x</td>
			<td>x</td>
			<td></td>
			<td></td>
			<td></td>
					<td></td>
			<td>x</td>
		</tr>
		<tr>
			<th>Same approach works in multiple host languages</th>
			<td></td>
			<td></td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
					<td>x</td>
			<td></td>
		</tr>
		<tr>
			<th>Integration with ARIA</th>
			<td></td>
			<td></td>
			<td>x</td>
			<td></td>
			<td></td>
					<td></td>
			<td></td>
		</tr>
		<tr>
			<th>Integration with HTML</th>
			<td></td>
			<td>x</td>
			<td></td>
			<td></td>
			<td></td>
					<td></td>
			<td>x</td>
		</tr>
		<tr>
			<th>Easy extensibility of vocabulary</th>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
					<td>x</td>
			<td></td>
		</tr>
		<tr>
			<th>Doesn't overload host language with many new features</th>
			<td>x</td>
			<td>x</td>
			<td></td>
			<td></td>
			<td>x</td>
					<td>x</td>
			<td></td>
		</tr>
	</tbody>
	<tbody>
		<tr>
			<th colspan="8">Functionality</th>
		</tr>
		<tr>
			<th>Multiple properties on same element</th>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td></td>
					<td></td>
			<td>x</td>
		</tr>
		<tr>
			<th>Integration with other vocabularies</th>
			<td>x</td>
			<td>x</td>
			<td></td>
			<td></td>
			<td></td>
					<td></td>
			<td></td>
		</tr>
		<tr>
			<th>Likely search engine support for content alternatives</th>
			<td>x</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
					<td></td>
			<td>x</td>
		</tr>
		<tr>
			<th>Multiple properties on different elements working together</th>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td></td>
					<td></td>
			<td>x</td>
		</tr>
		<tr>
			<th>Typed value support</th>
			<td>x</td>
			<td>x</td>
			<td></td>
			<td></td>
			<td></td>
					<td></td>
			<td>x</td>
		</tr>
	</tbody>
	<tbody>
		<tr>
			<th colspan="8">Strategy</th>
		</tr>
		<tr>
			<th>Avoid segration of "that accessibility stuff"</th>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
					<td></td>
			<td>x</td>
		</tr>
		<tr>
			<th>Clear path to joining other W3C personalization efforts</th>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td>x</td>
					<td>x</td>
			<td>x</td>
		</tr>
				<tr>
					<th>Likely stable approach not requiring later change to authored content</th>
					<td>x</td>
					<td>x</td>
					<td>x</td>
					<td></td>
					<td>x</td>
					<td>x</td>
					<td>x</td>
				</tr>
	</tbody>
</table>


### Lisa's table

<table>
		<thead><tr>
		<th>issue</th>
		<th>RDFa</th>
		<th>Microdata</th>
		<th>aria-</th>
		<th>aui-</th>
		<th>attribute</th>
		<th>attribute pair</th>
		<th>native</th>
		</tr></thead>
		<tbody>
		<tr>
		<th>require explicit support from host language</th>
		<td> </td><td> </td>
<td>x - via aria</td>
		<td>x </td>
		<td>x</td>
		<td>x</td>
		<td> </td>
		</tr>
	<tr>
	<th>bound to the dom - so will work with easy user agents like css</th>
		<td> </td>
		<td> </td>
		<td>x</td>
		<td>x</td>
		<td>mid</td>
		<td>mid</td>
<td>x</td>
		</tr>
	<tr>
			<th >multi platform support</th>
			<td> </td>
			<td> </td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
			<td>x</td>
		</tr>
	<tr>
			<th>authors - mistake prone</th>
	                 <td>XX</td>
			<td>xx</td>
			<td> </td>
			<td> </td>
			<td>x</td>
			<td>x</td>
			<td> </td>
		</tr>
	<tr>
			<th>author effort</th>
	                <td>xx</td>
			<td>xx</td>
			<td>x</td>
			<td>x</td>
			<td> </td>
			<td>x</td>
			<td>x</td>
		</tr>
	<tr>
			<th>user agent error prone</th>
	                <td>xx</td>
			<td>xx</td>
			<td> </td>
			<td> </td>
			<td> </td>
			<td> </td>
			<td> </td>
		</tr>

<tr><th>full feture support</th>
<td> </td>
<td> </td>
<td>theroticaly possibe</td>
<td>XX</td>
<td>with pairs</td>
<td>X</td>
<td>theroticaly possibe</td>
</tr>
</tbody>
</table>
	


# External Implementations 
**Resolved (27/08/2018) that this discussion is not needed to decide how to put vocabulary in content. However, it should be discussed later and there is a request for clear usecases and demo implementations.**

Decouples semantics from the DOM/presentation layer

## JSON-LD - JSON-based format to serialize Linked Data

Taken from [Issue #73](https://github.com/w3c/personalization-semantics/issues/73) Low level imperative API 

## JavaScript API - Accessibility Object Model

Gives access to lower level APIs and enables the author to define bindings to HTML

Taken from [Issue #73](https://github.com/w3c/personalization-semantics/issues/73) Low level imperative API 

## Web Annotation

Taken from [Issue #84](https://github.com/w3c/personalization-semantics/issues/84)

Input from Jason White - "A tool (e.g., custom user agent, proxy, browser extension) could maintain a list of trusted annotation providers, and match each page that the user accesses with a list of URIs of pages for which annotations are available."

## Additional Resources

The following are interpreted to be suggested resources which may be of interest in the research of implementations. These references are more specific to defining taxonomy and/or semantics.

Taken from [Issue #74](https://github.com/w3c/personalization-semantics/issues/74)

* [Activity Streams](https://www.w3.org/TR/activitystreams-core/)
* [schema.org actions](https://schema.org/Action) - [Related research](http://blog.sgo.to/2014/02/a-taxonomy-for-verbs.html)
* [Open Graph - Actions](https://developers.facebook.com/docs/sharing/opengraph/using-actions)
* [Gmail Actions](https://developers.google.com/gmail/markup/actions/actions-overview)
* [FrameNet](https://framenet.icsi.berkeley.edu/fndrupal/)
* [VerbNet](https://verbs.colorado.edu/~mpalmer/projects/verbnet.html)
* [WordNet](https://wordnet.princeton.edu/)