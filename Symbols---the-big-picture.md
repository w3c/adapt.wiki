After today's (2017-07-15) meeting I thought I'd write down my understanding of the big picture as there are quite a few parts.

## Requirements
Authors should be able to add AAC symbol references to content to support the meaning and provide an alternative for people who use symbols for their communication.  In this usecase symbols are their own language that is used to enhance other content, or completley replace it. Then, if a user's personalization preferences declare they like to see symbols they should be displayed.  Sometimes the content is only ever symbols - for example in communications charts.

## Markup
The mechanism for selecting the content that the symbols support should be flexible to alow authors to apply symbols to large areas or single words. Ideally it will use only standard HTML elements, probably &lt;div&gt; or &lt;span&gt;.

### Symbol references

The mechanics of providing the ref[s] to the specific symbol[s] should also use standard HTML mechanisms, most likely an new attribute to specify the symbol[s]. 

The mounting and encoding of references needs to be compatible with other personalization semantics mechansims - see [https://github.com/w3c/personalization-semantics/wiki/Options-for-symbol](Options for Symbol).

Ideally the HTML spec will eventually be extended to provide new markup for symbol references but until then existing user-land extension mechanism will be used eg `data-*` attributes.

Selection of specific references can be a manual process by the content author, by theird party subject experts (eg Speach Therapists) or even automated, perhaps using AI.

### Symbol set

Symbol sets are highly personal and may be localised so can be expected to be requested via personalisation preferences. However authors may want to specify a symbols set, or even a list of prioritised sets to be used with fallback specified set or referenced symbols is not available. This could possibly be specified as a list as per CSS font-family.
 
## Onotology

A single master ontology would appear to be preferable to letting each symbol set have it's own. Then other symbol sets will provide mappings to the master ontology. This would be easier to manage and should encourage some standardisation. There are a lot of issues wrapped up in this, including technical and political. For example what format will the ontology be in, where does it live, who is responsible for managing it? One posibility is to use the Bliss Symbols set.

A basic schema will be as simple as an
* ID for referenceing the symbol, eg `1234`
* A set of concepts, language elements  eg `crocodile, alligator`

Each symbol set would need to maintain a map from their own local id to this common ontology. The mapping could be community contributed - like TypeScript typings for npm packages.

See [https://github.com/w3c/personalization-semantics/wiki/July-8th-notes-on-Options-for-symbol](July 8th notes on Options for symbol)

## Rendering.
Ideally, this would be done by browsers which also process use preferences for personalisation. Until then this could be done at page code level using a code library, as a browser extension or even a javascript bookmarklet.