After today's (2017-07-15) meeting I thought I'd write down my understanding of the big picture as there are quite a few parts.

## Requirements
Authors should be able to add AAC symbol references to content to support the meaning and provide an alternative for people who use symbols for their communication.  In this use-case symbols are their own language that is used to enhance other content, or completely replace it. Then, if a user's personalization preferences declare they like to see symbols they should be displayed.  Sometimes the content is only ever symbols - for example in communications charts.

## Markup
The mechanism for selecting the content that the symbols support should be flexible to allow authors to apply symbols to large areas or single words. Ideally it will use only standard HTML elements, probably `<div>` or `<span>`.

>[JF: Actually, it will be via an ***attribute*** that can be applied to either a block-level or in-line element.

### Symbol references

The mechanics of providing the ref[s] to the specific symbol[s] should also use standard HTML mechanisms, most likely an new attribute to specify the symbol[s]. 

The mounting and encoding of references needs to be compatible with other personalization semantics mechanism - see [Options for Symbol](https://github.com/w3c/personalization-semantics/wiki/Options-for-symbol).

Ideally the HTML spec will eventually be extended to provide new markup for symbol references but until then existing user-land extension mechanism will be used eg `data-*` attributes.

Selection of specific references can be a manual process by the content author, by third party subject experts (e.g. Speech Therapists) or even automated, perhaps using A.I.

>[JF: Currently the "mounting" bit is being proposed as using Schema.org metadata annotation, as it can be authored as Microdata, RDFa or even as JSON. The other proposal is to use `<link rel...>`]

### Symbol set

Symbol sets are highly personal and may be localized so can be expected to be requested via personalization preferences. However authors may want to specify a symbols set, or even a list of prioritized sets to be used with fallback specified set or referenced symbols is not available. This could possibly be specified as a list as per CSS font-family.

>[JF: I'd be careful with taking the CSS comparison too far, as, for example, I don't think we should be contemplating any form of cascade. Instead, using one of the possible techniques contemplated for "mounting", it would only reference *one* symbol set, and not multiples (such as if this, else that, else the 3rd...)]
 
## Onotology

A single master ontology would appear to be preferable to letting each symbol set have it's own. Then other symbol sets will provide mappings to the master ontology. This would be easier to manage and should encourage some standardization. There are a lot of issues wrapped up in this, including technical and political. For example what format will the ontology be in, where does it live, who is responsible for managing it? One possibility is to use the Bliss Symbols set.

A basic schema will be as simple as an
* ID for referencing the symbol, eg `1234`
* A set of concepts, language elements  eg `crocodile, alligator`

Each symbol set would need to maintain a map from their own local id to this common ontology. The mapping could be community contributed - like TypeScript typings for npm packages.

See [July 8th notes on Options for symbol](https://github.com/w3c/personalization-semantics/wiki/July-8th-notes-on-Options-for-symbol)

>[JF: I'd also be careful about how much "community mapping" we'd suggest - there needs to be a formal process to add symbol reference numbers to the collection that meets our needs as well. "Public" wikis is likely below the bar of acceptable, however mechanisms such as what Schema.org uses to add new terms to their taxonomy would likely suffice. It's about degrees of permission to change the "Master List"]

## Rendering.
Ideally, this would be done by browsers which also process use preferences for personalization. Until then this could be done at page code level using a code library, as a browser extension or even a javascript bookmarklet.

>[JF: Indeed, and personally I envision these types of helper-tools 'bundling' the symbol set they ultimately use: that what we are envisioning is not URI references to each symbol that would be used in our actual mark-up, but rather that our metadata declaration simply informs the user-agent that: 
<br>a) the document has mark-up that supports symbol transformation, and 
<br>b) the Key# to symbol "look-up" table can be found at a specified URI. If the URI points to "Bliss", then the helper tool renders the image either from a locally-bundled version of the symbols OR via a URI reference, but that is determined by the look-up table and the helper-app: all the author need provide is a reference number, and all of the other magic happens elsewhere (i.e. the helper application / browser extension / other tool in the user-agent stack.]