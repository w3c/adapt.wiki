# Wiki Page: Gap Analysis Methodology

## Introduction and Audience

The [WAI-Adapt specifications](https://www.w3.org/WAI/adapt/) enable web authors to personalize how content is presented in order to meet their needs and preferences. A working draft of attributes proposed includes
* [action](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#action-explanation)
* [destination](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#destination-explanation)
* [purpose](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#purpose-explanation)
* [simplification](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#simplification-explanation)
* [distraction](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#distraction-explanation)

In our work at WAI-Adapt we often compare our proposals with existing specifications. Some of these were listed in this [wiki page](https://github.com/w3c/adapt/wiki/Related-vocabularies). Following the FPWD publication and socializing the proposal, new questions were raised regarding the need for new attributes, and whether current or planned HTML attributes already delivered such benefits. [The WAI-Adapt Task Force](https://www.w3.org/WAI/APA/task-forces/adapt/) decided to undertake a detailed gap analysis, comparing the proposed WAI_Adapt attribute with any other markup that may be perceived delivering the same or similar benefit. 

This wiki page presents the gap analysis undertaken. 

The target audience for this page is professionals who are responsible for evaluating organizational processes and identifying areas for improvement.

## Methodology

The gap analysis methodology is a useful tool for identifying the differences between two items. This technique involves comparing the current item (this item, from our proposed specification) with a reference item (that item, from another source) to identify similarities and differences. The analysis can be used to identify areas of overlap, and take decisions regarding whether current item's abilities exceed the reference item's.

### Gap Analysis Table

| This item | That item | Similarities | Delta |
|-----------|-----------|--------------|-------|
| Item A    | Item B    | Both are products | Item A is a physical product, while Item B is a digital product |
| Process X | Process Y | Both involve customer interactions | Process X is manual, while Process Y is automated |
| Attribute O | Attribute P | Both turn the element blue | P cannot turn a single letter blue; O enables more granular control |

### Impact assessment and decision

Impact assessment: Once the gap has been established, an impact assessment articulates the impact that the gap has on the user's experience. 

Decision: The WAI-Adapt TF then memorializes its decision regarding the items compared.

## Gap Analyses 

### Microformat

Microformats are a set of defined HTML classes created to serve as consistent and descriptive metadata about an element, designating it as representing a certain type of data (such as contact information geographic coordinates, events, blog posts, products, recipes, etc.).[3] They allow software to process the information reliably by marking up the HTML with set classes such as [h-adr](http://microformats.org/wiki/microformats2#h-adr) for physical and postal addresses.

OVERLAP:
* can express element-level semantics 
* can express the types of semantics that we want to convey in WAI-Adapt
* they are very flexible. 

DELTA: 
* no fixed versioning
* relies on generic HTML 
* downstream tooling like AT may need versioning
* does not use semantic elements


[1] https://github.com/w3c/adapt/wiki/Related-vocabularies
[2] http://microformats.org/wiki/about, http://microformats.org/wiki/microformats2
[3] https://en.wikipedia.org/wiki/Microformat

### @REL

The rel attribute defines the relationship between a linked resource and the current document [1]. 142 various values are sourced from the [IANA](https://www.iana.org/assignments/link-relations/link-relations.xhtml) registry defined by [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288.html)listing 121 values at the time of this writing; the WHATWG HTML5 list of [link types](https://html.spec.whatwg.org/multipage/links.html#link-type-external) that lists 24; and the Microformats Wiki list of [existing rel values](https://microformats.org/wiki/existing-rel-values) that lists 39. 


OVERLAP:
* can express element-level semantics 

DELTA:
* rel has many potential values which can deluge and confuse authors.
* rel restricts which values can apply to which types of tags. For example, [external may not be used with the tag, <link>](https://html.spec.whatwg.org/multipage/links.html#link-type-external). 

[1] https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel

### Autocomplete

Autocomplete works in tandem with browsers and enables.... [1]

DELTA:
* autocomplete is only for form fields. WAI-Adapt can go on any element, not just form fields.

OPEN QUESTIONS:
* Can we ask WHATWG can we put autocomplete on more things? 

[1] https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete


### CSS Media Queries

CSS Media Queries Media allow authors to conditionally apply styles.... 


### DPUB

Definition....

## Conclusion

Should WAI-Adapt decide to accept one of the existing alternatives, and do not pass a new specification, the TF should consider publishing a note advocating for these attributes being used in the ways intended by WAI-Adapt, as they assist people to personalize web sites in general, and particularly for people with certain types of disabilities. 

## References

[A] [Sample implementations](http://matatk.agrip.org.uk/personalization-semantics-explorations/module1-2020-01.html) of [action](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#action-explanation), [destination](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#destination-explanation) and [purpose](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#purpose-explanation)



