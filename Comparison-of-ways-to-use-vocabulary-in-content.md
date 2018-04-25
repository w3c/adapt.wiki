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

## `aui-` Attributes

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

## Single Attribute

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
<thead><tr><th>Feature</th><th>RDFa</th><th>Microdata</th><th>aria-</th><th>aui-</th><th>attribute</th></tr></thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

