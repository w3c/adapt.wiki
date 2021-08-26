**Note: This document is in the early stages of development and its URL may change before it is ready for public review.**

-   [Introduction](#introduction)
-   [Feedback requested](#feedback-requested)
-   [Summary: Full table for comparison](#summary-full-table-for-comparison)
-   [Approaches](#approaches)
    -   [Current: Three separate attributes](#current-three-separate-attributes)
    -   [Three separate attributes with shared values](#three-separate-attributes-with-shared-values)
    -   [Merging action and destination attribute names](#merging-action-and-destination-attribute-names)
    -   [Merging action, destination and purpose attribute names](#merging-action-destination-and-purpose-attribute-names)

## Introduction

This specification details a set of attributes named “action”, “destination” and “purpose” as well as their allowed values. We have considered some alternatives to this specific set of attribute names and values. You can find an overview of these on this page. We are seeking feedback from web content authors and user agent/extension implementers on these options.

**Note: Matthew is working on a link to the demo page, to be added here.**

## Feedback requested

Here are some specific questions we are seeking feedback on.

-   Do you feel that any particular approach is most appropriate? (Why/Why Not?)

-   Do you have important use cases that were not covered?

-   Do you have important use cases that would not be possible under any given approach?

## Summary: Full table for comparison

Here is the full matrix of possible code samples. **Please note this table requires horizontal scrolling.** A [standalone version of the summary table](https://raw.githack.com/w3c/personalization-semantics/gh-pages/review-of-approaches-for-action-destination-purpose.html) is available—and will need to be kept up-to-date with any changes here.

<table>
<thead>
<tr class="header">
<th><strong>Use-case</strong></th>
<th><strong>Current spec</strong></th>
<th><p><strong>Current spec with some shared attribute values</strong></p>
<p>@action and @destination are separate but some of the values are shared.</p></th>
<th><p><strong>Merging action and destination</strong></p>
<p>@action and @destination are merged and called @action-destination (a placeholder name)</p>
<p>@purpose is used for input controls, and static content.</p></th>
<th><p><strong>Merging action, destination and purpose</strong></p>
<p>Instead of @action, @destination and @purpose, there is a single @purpose attribute.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th scope="row"><p><strong>Copy to clipboard button</strong></p>
<p>A traditional button that would trigger a copy of the selected content to be placed on the clipboard.</p></th>
<td>

``` html
<button action="copy">Copy</button>
```

</td>
<td>

``` html
<button action="copy">Copy</button>
```

</td>
<td>

``` html
<button action-destination="copy">Copy</button>
```

</td>
<td>

``` html
<button purpose="copy">Copy</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Help link</strong></p>
<p>A traditional hyperlink to a separate HTML document that provides help information.</p></th>
<td>

``` html
<a href="..." destination="help">Help</a>
```

</td>
<td>

``` html
<a href="..." destination="help">Help</a>
```

</td>
<td>

``` html
<a href="..." action-destination="help">Help</a>
```

</td>
<td>

``` html
<a href="..." purpose="help">Help</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Telephone number input</strong></p>
<p>A traditional input element that requests the user's home phone number. HTML autocomplete values are used to convey the meaning.</p></th>
<td>

``` html
<input purpose="home tel">
```

</td>
<td>

``` html
<input purpose="home tel">
```

</td>
<td>

``` html
<input purpose="home tel">
```

</td>
<td>

``` html
<input purpose="home tel">
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Button to submit log-in form</strong></p>
<p>The button on the actual log in form (whether this is on a separate page, or in a dialog) to submit the log in form to the server.</p></th>
<td>

``` html
<button type="submit" action="submit">Submit</button>
```

</td>
<td>

``` html
<button type="submit" action="submit">Submit</button>
```

</td>
<td>

``` html
<button type="submit" action-destination="submit">Submit</button>
```

</td>
<td>

``` html
<button type="submit" purpose="submit">Submit</button>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Link to log in page</strong></p>
<p>Another example of a traditional hyperlink to a separate HTML document, specifically one that provides a form that allows the user to log in.</p></th>
<td>

``` html
<a href="..." destination="signin">Log in</a>
```

</td>
<td>

``` html
<a href="..." destination="signin">Log in</a>
```

</td>
<td>

``` html
<a href="..." action-destination="signin">Log in</a>
```

</td>
<td>

``` html
<a href="..." purpose="signin">Log in</a>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Link to start the checkout process on a new page</strong></p>
<p>A traditional HTML link that initiates the checkout process by taking the user to a simplified full-page experience (common with online shopping sites, to improve success rates).</p>
<p>Note: "checkout" is specified as an action so is not valid to attach to links in the current spe</p></th>
<td>(out of scope)</td>
<td>

``` html
<a href="..." destination="checkout">Check out</a>
```

</td>
<td>

``` html
<a href="..." action-destination="checkout">Check out</a>
```

</td>
<td>

``` html
<a href="..." purpose="checkout">Check out</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Help button</strong></p>
<p>A traditional button that triggers a dialog to open; the contents of the dialog provide help information.</p></th>
<td>

``` html
<button action="opens-in-page-dialog" destination="help">Help</button>
```

</td>
<td>

``` html
<button action="help">Help</button>
```

</td>
<td>

``` html
<button action-destination="help">Help</button>
```

</td>
<td>

``` html
<button purpose="help">Help</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Contact telephone number (content)</strong></p>
<p>Static content in the document that has some meaning.</p></th>
<td>(out of scope)</td>
<td>(out of scope)</td>
<td>

``` html
<p purpose="work tel">
```

</td>
<td>

``` html
<p purpose="work tel">
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Button to open a log in form</strong></p>
<p>A traditional button that opens a dialog on the current page that contains a log in form.</p></th>
<td>(out of scope)</td>
<td>

``` html
<button action="signin">Log in</button>
```

</td>
<td>

``` html
<button action-destination="signin">Log in</button>
```

</td>
<td>

``` html
<button purpose="signin">Log in</button>
```

</td>
</tr>
</tbody>
</table>

## Approaches

### Current: Three separate attributes

This represents the spec as-is.

#### Code samples

<table>
<thead>
<tr class="header">
<th><strong>Use-case</strong></th>
<th><strong>Current spec</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th scope="row"><p><strong>Copy to clipboard button</strong></p>
<p>A traditional button that would trigger a copy of the selected content to be placed on the clipboard.</p></th>
<td>

``` html
<button action="copy">Copy</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Help link</strong></p>
<p>A traditional hyperlink to a separate HTML document that provides help information.</p></th>
<td>

``` html
<a href="..." destination="help">Help</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Telephone number input</strong></p>
<p>A traditional input element that requests the user's home phone number. HTML autocomplete values are used to convey the meaning.</p></th>
<td>

``` html
<input purpose="home tel">
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Button to submit log-in form</strong></p>
<p>The button on the actual log in form (whether this is on a separate page, or in a dialog) to submit the log in form to the server.</p></th>
<td>

``` html
<button type="submit" action="submit">Submit</button>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Link to log in page</strong></p>
<p>Another example of a traditional hyperlink to a separate HTML document, specifically one that provides a form that allows the user to log in.</p></th>
<td>

``` html
<a href="..." destination="signin">Log in</a>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Link to start the checkout process on a new page</strong></p>
<p>A traditional HTML link that initiates the checkout process by taking the user to a simplified full-page experience (common with online shopping sites, to improve success rates).</p>
<p>Note: "checkout" is specified as an action so is not valid to attach to links in the current spe</p></th>
<td>(out of scope)</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Help button</strong></p>
<p>A traditional button that triggers a dialog to open; the contents of the dialog provide help information.</p></th>
<td>

``` html
<button action="opens-in-page-dialog" destination="help">Help</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Contact telephone number (content)</strong></p>
<p>Static content in the document that has some meaning.</p></th>
<td>(out of scope)</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Button to open a log in form</strong></p>
<p>A traditional button that opens a dialog on the current page that contains a log in form.</p></th>
<td>(out of scope)</td>
</tr>
</tbody>
</table>

#### Possible reasons for

-   Clear demarcation of attribute names for authors.

-   Clear separation of attribute values.

#### Possible reasons against

-   More complex to mark up certain constructs; have to use “destination” on some things that would normally be considered “actions”.

-   Redundant semantics from the machine’s perspective.

### Three separate attributes with shared values

This allows some of the attribute values to be shared between action and destination attributes, but the two separate attributes can still be named.

#### Code samples

<table>
<thead>
<tr class="header">
<th><strong>Use-case</strong></th>
<th><p><strong>Current spec with some shared attribute values</strong></p>
<p>@action and @destination are separate but some of the values are shared.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th scope="row"><p><strong>Copy to clipboard button</strong></p>
<p>A traditional button that would trigger a copy of the selected content to be placed on the clipboard.</p></th>
<td>

``` html
<button action="copy">Copy</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Help link</strong></p>
<p>A traditional hyperlink to a separate HTML document that provides help information.</p></th>
<td>

``` html
<a href="..." destination="help">Help</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Telephone number input</strong></p>
<p>A traditional input element that requests the user's home phone number. HTML autocomplete values are used to convey the meaning.</p></th>
<td>

``` html
<input purpose="home tel">
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Button to submit log-in form</strong></p>
<p>The button on the actual log in form (whether this is on a separate page, or in a dialog) to submit the log in form to the server.</p></th>
<td>

``` html
<button type="submit" action="submit">Submit</button>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Link to log in page</strong></p>
<p>Another example of a traditional hyperlink to a separate HTML document, specifically one that provides a form that allows the user to log in.</p></th>
<td>

``` html
<a href="..." destination="signin">Log in</a>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Link to start the checkout process on a new page</strong></p>
<p>A traditional HTML link that initiates the checkout process by taking the user to a simplified full-page experience (common with online shopping sites, to improve success rates).</p>
<p>Note: "checkout" is specified as an action so is not valid to attach to links in the current spe</p></th>
<td>

``` html
<a href="..." destination="checkout">Check out</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Help button</strong></p>
<p>A traditional button that triggers a dialog to open; the contents of the dialog provide help information.</p></th>
<td>

``` html
<button action="help">Help</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Contact telephone number (content)</strong></p>
<p>Static content in the document that has some meaning.</p></th>
<td>(out of scope)</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Button to open a log in form</strong></p>
<p>A traditional button that opens a dialog on the current page that contains a log in form.</p></th>
<td>

``` html
<button action="signin">Log in</button>
```

</td>
</tr>
</tbody>
</table>

#### Possible reasons for

-   Keeps the current separation of attribute names, for authors.

-   But allows the sharing of some values to make certain constructs easier to mark up.

#### Possible reasons against

-   Sharing some attribute values may confuse authors as to which attribute name to use.

-   Redundant semantics from the machine’s perspective.

### Merging action and destination attribute names

This merges the current “action” and “destination” attributes and calls them “action-destination”, which is a placeholder name. The current “purpose” attribute is kept for inputs, and can be applied to static content.

#### Code samples

<table>
<thead>
<tr class="header">
<th><strong>Use-case</strong></th>
<th><p><strong>Merging action and destination</strong></p>
<p>@action and @destination are merged and called @action-destination (a placeholder name)</p>
<p>@purpose is used for input controls, and static content.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th scope="row"><p><strong>Copy to clipboard button</strong></p>
<p>A traditional button that would trigger a copy of the selected content to be placed on the clipboard.</p></th>
<td>

``` html
<button action-destination="copy">Copy</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Help link</strong></p>
<p>A traditional hyperlink to a separate HTML document that provides help information.</p></th>
<td>

``` html
<a href="..." action-destination="help">Help</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Telephone number input</strong></p>
<p>A traditional input element that requests the user's home phone number. HTML autocomplete values are used to convey the meaning.</p></th>
<td>

``` html
<input purpose="home tel">
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Button to submit log-in form</strong></p>
<p>The button on the actual log in form (whether this is on a separate page, or in a dialog) to submit the log in form to the server.</p></th>
<td>

``` html
<button type="submit" action-destination="submit">Submit</button>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Link to log in page</strong></p>
<p>Another example of a traditional hyperlink to a separate HTML document, specifically one that provides a form that allows the user to log in.</p></th>
<td>

``` html
<a href="..." action-destination="signin">Log in</a>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Link to start the checkout process on a new page</strong></p>
<p>A traditional HTML link that initiates the checkout process by taking the user to a simplified full-page experience (common with online shopping sites, to improve success rates).</p>
<p>Note: "checkout" is specified as an action so is not valid to attach to links in the current spe</p></th>
<td>

``` html
<a href="..." action-destination="checkout">Check out</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Help button</strong></p>
<p>A traditional button that triggers a dialog to open; the contents of the dialog provide help information.</p></th>
<td>

``` html
<button action-destination="help">Help</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Contact telephone number (content)</strong></p>
<p>Static content in the document that has some meaning.</p></th>
<td>

``` html
<p purpose="work tel">
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Button to open a log in form</strong></p>
<p>A traditional button that opens a dialog on the current page that contains a log in form.</p></th>
<td>

``` html
<button action-destination="signin">Log in</button>
```

</td>
</tr>
</tbody>
</table>

#### Possible reasons for

-   Simpler in mark-up terms, as the two attributes are processed in the same way by user agents.

-   (placeholder)

#### Possible reasons against

-   (placeholder)

-   (placeholder)

### Merging action, destination and purpose attribute names

#### Code samples

<table>
<thead>
<tr class="header">
<th><strong>Use-case</strong></th>
<th><p><strong>Merging action, destination and purpose</strong></p>
<p>Instead of @action, @destination and @purpose, there is a single @purpose attribute.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th scope="row"><p><strong>Copy to clipboard button</strong></p>
<p>A traditional button that would trigger a copy of the selected content to be placed on the clipboard.</p></th>
<td>

``` html
<button purpose="copy">Copy</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Help link</strong></p>
<p>A traditional hyperlink to a separate HTML document that provides help information.</p></th>
<td>

``` html
<a href="..." purpose="help">Help</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Telephone number input</strong></p>
<p>A traditional input element that requests the user's home phone number. HTML autocomplete values are used to convey the meaning.</p></th>
<td>

``` html
<input purpose="home tel">
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Button to submit log-in form</strong></p>
<p>The button on the actual log in form (whether this is on a separate page, or in a dialog) to submit the log in form to the server.</p></th>
<td>

``` html
<button type="submit" purpose="submit">Submit</button>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Link to log in page</strong></p>
<p>Another example of a traditional hyperlink to a separate HTML document, specifically one that provides a form that allows the user to log in.</p></th>
<td>

``` html
<a href="..." purpose="signin">Log in</a>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Link to start the checkout process on a new page</strong></p>
<p>A traditional HTML link that initiates the checkout process by taking the user to a simplified full-page experience (common with online shopping sites, to improve success rates).</p>
<p>Note: "checkout" is specified as an action so is not valid to attach to links in the current spe</p></th>
<td>

``` html
<a href="..." purpose="checkout">Check out</a>
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Help button</strong></p>
<p>A traditional button that triggers a dialog to open; the contents of the dialog provide help information.</p></th>
<td>

``` html
<button purpose="help">Help</button>
```

</td>
</tr>
<tr class="even">
<th scope="row"><p><strong>Contact telephone number (content)</strong></p>
<p>Static content in the document that has some meaning.</p></th>
<td>

``` html
<p purpose="work tel">
```

</td>
</tr>
<tr class="odd">
<th scope="row"><p><strong>Button to open a log in form</strong></p>
<p>A traditional button that opens a dialog on the current page that contains a log in form.</p></th>
<td>

``` html
<button purpose="signin">Log in</button>
```

</td>
</tr>
</tbody>
</table>

#### Possible reasons for

-   Simpler; the user agent doesn’t need to distinguish between the names.

-   (placeholder)

#### Possible reasons against

-   Lower readability for human authors

-   (placeholder)
