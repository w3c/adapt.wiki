# Wiki Page: Gap Analysis Methodology

## Introduction and Audience

The [WAI-Adapt specifications](https://www.w3.org/WAI/adapt/) enable web authors to personalize how content is presented in order to meet their needs and preferences. A working draft of attributes proposed includes
* [action](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#action-explanation)
* [destination](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#destination-explanation)
* [purpose](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#purpose-explanation)
* [simplification](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#simplification-explanation)
* [distraction](https://raw.githack.com/w3c/adapt/CR-content-2022-07-26/content/index.html#distraction-explanation)

Comparisons between the proposed WAI-Adapt attributes and existing specifications are often heard in our work. Some of these were listed in this [wiki page](https://github.com/w3c/adapt/wiki/Related-vocabularies). Following the FPWD publication and socializing the proposal, new questions were raised regarding the need for new attributes, and whether current or planned HTML attributes already delivered such benefits. [The WAI-Adapt Task Force](https://www.w3.org/WAI/APA/task-forces/adapt/) decided to undertake a detailed gap analysis, comparing the proposed WAI_Adapt attribute with any other markup that may be perceived delivering the same or similar benefit. 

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

Microformats [1] are ....

OVERLAP:
* can express element-level semantics 
* can express the types of semantics that we want to convey in WAI-Adapt
* they are very flexible. 

DELTA: 
* no fixed versioning
* downstream tooling like AT may need versioning
* does not use semantic elements


[1] https://github.com/w3c/adapt/wiki/Related-vocabularies
[2] http://microformats.org/wiki/about

### @REL

The rel attribute defines the relationship between a linked resource and the current document [1].

OVERLAP:
* can express element-level semantics 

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



