This relates to the issue [Does personalization semantics work as an ARIA module?](https://github.com/w3c/personalization-semantics/issues/54). Below are proposed approaches to use personalization semantics in content, with pros and cons for host languages, authors, and user agents. At the bottom is a direct comparison of the approaches by various characteristics.

## RDFa

Use [RDFa](https://www.w3.org/TR/rdfa-lite/) to attach personalization semantics to content. Requires a namespace URI which is proposed to be `https://www.w3.org/ns/aui/`.

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
* Does not require explicit support from host language, if they support RDFa.
</td>
<td>
* Not supported if RDFa not supported by host language.
</td>
</tr>
<tr>
<th>Authors</th>
<td>
* Well-defined integration with other vocabularies.
* Allows rich relation expression.
</td>
<td>
* Complex to author, requires several attributes to add a simple property.
* Default subject is the page, more complex to annotate an element in the page.
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
* May integrate easily with semantic indexing services such as search engines.
</td>
<td>
* RDFa not processed in end-user agents.
* Even simplistic processing requires looking at several attributes, and could be error-prone.
* Namespace-aware processing (the correct way) is another layer of complexity in support, not generally available in end-user agents.
</td>
</tbody>
</table>

## HTML Microdata

Use [HTML Microdata](https://www.w3.org/TR/microdata/) to attach personalization semantics to content. Requires a vocabulary identification URI which is proposed to be `https://www.w3.org/ns/aui/`.

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
* Does not require explicit support from host language.
</td>
<td>
* Only supported by HTML.
</td>
</tr>
<tr>
<th>Authors</th>
<td>
* Uses a potentially familiar language for custom semantic annotation. 
</td>
<td>
* Somewhat complex to implement, requires several attributes to attach a simple property.
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
</td>
<td>
* Microdata currently not well supported.
* Requires processing of several attributes.
</td>
</tr>
</tbody>
</table>

## `aria-` Attributes

Apply properties to content with attributes whose name is the property name prefixed by "aria-". Requires approval from the ARIA Working Group to create these attributes. 

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
* No special support required if already supporting ARIA.
</td>
<td>
* Not supported if ARIA in general not supported.
* Not an available option if the ARIA WG does not accept the vocabulary as part of ARIA.
</td>
</tr>
<tr>
<th>Authors</th>
<td>
* Relatively simple to author, one attribute per property.
* Authors interested in accessibility may already be familiar with ARIA.
</td>
<td>
* Potential confusion with other ARIA features.
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
* Only simple attribute recognition required.
</td>
<td>
* Potential confusion handling attributes since aria- attributes generally trigger accessibility API mapping response.
</td>
</tr>
</tbody>
</table>

## `aui-` Attributes

Apply properties to content with attributes whose name is the property name prefixed by "aui-". Requires approval from the Web Platform Working Group to create these attributes in HTML. 

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
* Straightforward to add attributes, or ignore unrecognized ones.
</td>
<td>
* Requires explicit support from host language maintainer to add in a valid way.
* Requires negotiation with maintainers of each host language.
</td>
</tr>
<tr>
<th>Authors</th>
<td>
* Relatively simple to author, one attribute per property.
* Less confusion with other attributes.
</td>
<td>
* Another set of accessibility-specific prefixed attributes.
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
* Only simple attribute recognition required.
</td>
<td>
* Requires looking for a new class of attributes.
</td>
</tr>
</tbody>
</table>

## Single Attribute

Apply all properties to content via values of a single new attribute, placeholder name `purpose`. In order to cram both properties and values into a single attribute value, property names and values would have to be concatenated, or the vocabulary rejiggered (directly or via mapping algorithm) to avoid use of values.

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td>
* Easier to support adding one attribute than many.
</td>
<td>
* Cramming both properties and values into an attribute value mean a more complex mapping from the vocabulary to language implementation.
* Still requires negotiation of the new attribute.
* Must be negotiated for each host language.
* Can't support multiple properties on same element unless allowing token lists which is more complex to support.
</td>
</tr>
<tr>
<th>Authors</th>
<td>
* Relatively easy to support a single attribute.
</td>
<td>
* Large set of values required for the attribute could be difficult to remember.
* Supporting multiple properties on the same element more difficult.
</td>
</tr>
<tr>
<th>User Agents</th>
<td>
* Only one attribute to support.
</td>
<td>
* Potentially more complicated attribute value parsing.
</td>
</tr>
</tbody>
</table>

## Native Host Language Features

<table>
<thead><tr><td></td><th>Pros</th><th>Cons</th></tr></thead>
<tbody>
<tr>
<th>Host Languages</th>
<td></td>
<td></td>
</tr>
<tr>
<th>Authors</th>
<td></td>
<td></td>
</tr>
<tr>
<th>User Agents</th>
<td></td>
<td></td>
</tr>
</tbody>
</table>

## Overall Summary

<table>
<thead><tr><th>Feature</th><th>RDFa</th><th>Microdata</th><th>aria-</th><th>aui-</th><th>attribute</th><th>native</th></tr></thead>
<tbody>
<tr>
<th></th>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

