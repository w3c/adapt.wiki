**Authors:**

**Participate**

**Table of Contents [if the explainer is longer than one printed page]**

# Facilitating Customization <br> (For Users with Cognitive Impairments)

People have very different needs. Some people cannot process numeric information (dyscalculia), but others prefer numbers to words. Some people with severe language disabilities use symbols to represent words; some people need (or want) simplified user-interfaces. One of the main challenges is transforming content for these different needs. 

**This specification is designed to enable authors to add extra semantic information about content at the element level, using a collection of new attribute values and (in most cases) a fixed token list (taxonomy).**

## Goals
The goal of these attributes and values is to enable personalisation for the individual user, including providing extra support, transforming the UI through the addition, removal, or adaptation of content that has a negative impact on the primary user-group, and enabling new user agents for people with learning and cognitive disabilities.

Adding the element-level semantics presented in these specifications will enable user agents and helper-applications to adapt the content for the individual needs of the user.  It enables people with cognitive and learning disabilities to join the online community and share information and communicate across groups. It facilitates presenting content in very different ways, depending on the users' preference. 

The Specification consists of three modules and an Explainer, of which the Explainer and First Module are currently at wide review, and the other two Modules currently under revision. Each of the modules consists of a collection of new attributes (currently using data-* naming convention), and each attribute references either a specific taxonomy term (token), or in [some instances](https://w3c.github.io/personalization-semantics/help/index.html#literal-explanation) requires additional strings of text from the content author, as illustrated in this example for data-literal: 

&nbsp;&nbsp;&nbsp;  **_It is_** `<span data-literal="raining hard">` **_raining cats and dogs_** `</span>`. 

### Modules: 

The Personalization Semantics will consists of three modules. They are:
* **[Content](https://w3c.github.io/personalization-semantics/content/index.html):** The Content module provides a vocabulary of terms that can be used to enhance web content with information about controls, symbols, and user interface elements,
* **[Help and Support](w3c.github.io/personalization-semantics/help/index.html):** The Help and Support module addresses adding information about the content to enable help scaffolding and additional support for different user scenarios and 
* **[Tools](https://w3c.github.io/personalization-semantics/tools/index.html):** The Tools module addresses adding information about the content to enable user agents and new extensions that support the user such as adaptable breadcrumbs. Explainer and 1st  modules are currently at wide review.

## Non-goals
While the intention of this work is to introduce a new set of attributes to support Personalization, the following work items are out of scope:

* Develop an API for browsers or other user-agents
* Develop or produce supporting technology (browser extension, stand-alone software, etc.)
* Develop or produce an authoring tool to support the new attributes
* Produce a symbol set for data-symbol
We encourage a the development of these items and a list of implementations can be found on our wiki.

## Vocabulary Implementations

At the present stage of development, the Personalization Semantics vocabulary can be used in HTML content using data- attributes [html5]. Attributes in this form can be used in valid HTML to implement features recognized by browser extensions or other special processors. Personalization Semantics is using this approach to gain early implementation experience of the features in a way that is simple and likely to be accepted within the web ecosystem as an interim approach.

For this publication of Personalization Semantics, the task force has accepted the name and values of three attributes for the Content module:

* data-action
* data-destination
* data-purpose
Other properties in the vocabulary are not yet mature enough to suggest using them in production HTML with data- attributes. Examples of those properties in the modules are to facilitate review, not to suggest implementation. See the discussion Prototypes with data dash.

**NOTE**
The HTML data- attribute syntax is not intended to be used for long-term wide-scale features. The task force is using this approach at the moment to gain implementation experience and demonstrate the usefulness of Personalization Semantics in practice. Content authors and user agent implementers should be aware that the recommended approach to use the vocabulary is expected to change, and structure their implementation in a manner that will facilitate the transition to a new syntax.



## Detailed design discussion and technology comparison summary
The task force reviewed various vocabulary options before deciding upon the use of the data- HTML attribute syntax. The list of technologies included:

### Considered alternatives:
Alternatives considered include: 
* RDFa Lite
* HTML Microdata
* Additional ARIA-* attributes
* AUI-* a new, personalization specific set of attributes
* A new single attribute, purpose, to encode both properties and values
* A new single attribute with properties and values encoded using inline css syntax of key/value pairs
* An extension of the above single attribute using CSS key/value pairs and simple text content
* Three new attributes for token, value, and URI, respectively
* Value pairs - a personalization type attribute and an associated value attribute.
* Negotiate new personalization attributes into native host languages
* Embed personalization data via JavaScript Object Notation (JSON)
* Use of the existing data- attribute mechanism of HTML

These alternatives were analysed for the following considerations: 
* Authoring - ease of authoring and potential ambiguity between personalization and existing features
* User Agents - ease of determining and parsing the properties & values and the ability to implement as an extension
* Host Languages - requirement for special host language support, works in multiple languages, integrates with ARIA and HTML, easy extension of the vocabulary, and needed number of new features
* Functionality - necessity of multiple properties and interaction between properties, integration with other vocabularies, likely search engine support for content alternatives, and typed value support
* Strategy - avoid segregation of accessibility from other features, provide a clear path to join with other W3C personalization efforts, and stable enough to avoid modification of authored content over time


We presented some of these options at the TPAC 2018 Personalization Plenary Day presentation and provided a working example using the data- attribute to add personalization features. The data- solution was recommended by representatives of several working groups attending our presentation and discussions. See the Vocabulary Implementations section in the Explainer document for further details on the use of data- attributes. The details of our research and discussion is documented on the Comparison of ways to use vocabulary in content and Prototypes with data dash pages in our Wiki.

## Examples of Motivating Use Cases, or Scenarios
Note that this work is limited to adding element-level information to authored content. The design of the user agents is outside the scope of this work.
It is envisioned that user agents such as browser extensions and assistive technology that use the syntax to manipulate the content to meet the user’s need. For example, the user agent may also use user preferences for different interface options – either for the individual or as a popular “skin”. alternatively, the web author can also include an open-source script that enables the personalization for the user. However, it is up to the implementers how the semantics are used. Examples of implementations are at https://github.com/w3c/personalization-semantics/wiki/Implementations-of-Semantics

### Key scenarios
The Personalization Task Force have identified a number of important use-case and scenarios, detailed below. They include:

* [Easily Distracted / Overwhelmed](https://github.com/w3c/personalization-semantics/wiki/restructure-of-the-explainer/_edit#easily-distracted--overwhelmed)
* [Difficulty Understanding Numbers](https://github.com/w3c/personalization-semantics/wiki/restructure-of-the-explainer/_edit#difficulty-understanding-numbers)
* [Mild-Moderate Language Impairment / Learning Disability](https://github.com/w3c/personalization-semantics/wiki/restructure-of-the-explainer/_edit#mild-moderate-language-impairment--learning-disability)
* [Severe Language Impairment](https://github.com/w3c/personalization-semantics/wiki/restructure-of-the-explainer/_edit#severe-language-impairment)
* [Working Memory and Short-term Memory Impairment](https://github.com/w3c/personalization-semantics/wiki/restructure-of-the-explainer/_edit#working-memory-and-short-term-memory-impairment)

#### Easily Distracted / Overwhelmed
Someone who is either easily distracted or can be easily overwhelmed with too much information on a web page needs the ability to simplify the page to just the critical information and suppress anything that is not integral to the understanding and use of the page.

Example: You want to get the latest weather report for your city and go to the www.weather.com website. Finding the actual weather forecast is actually a little challenging even if you have no disabilities due to all the advertisements above, beside and below the information you actually want, there is also today's top stories, trending news, and social media to ignore. If you are easily overwhelmed or distracted getting the key information about today's weather is a challenge. Having the ability to personalize and strip away all but the key information (i.e. just the weather forecast for my city) is critical for this user.

In this example, the author of this webpage would mark the `<section>`, `<p>`, or `<div>` that contains the actual weather report and any associated tools to manipulate the weather report (i.e. city search, hourly vs. 5 day forecast, etc.) as `data-simplification = "critical"`, and mark the other content as "medium" (default) or "low".

For websites which rely on Advertising revenue, this may be difficult to completely suppress however we envision that this attribute could facilitate locating the most critical sections of a website above anything that is a lower priority. (i.e. Content re-ordering)

#### Difficulty Understanding Numbers
Someone who has dyscalculia and therefore has difficulty understanding numbers which means they have a hard time understanding websites that use numbers to convey information. Therefore this numeric information must be provided in an alternative format that the user can understand.

Example: You want to get the latest weather report for your city and go to www.weather.com website. For today’s forecast, it shows a high of 95℉ and a low of 40℉, which is not helpful for this particular user. Allowing this numeric information to be presented instead as an image, symbol, or text would benefit the user (i.e. instead of 95℉, a picture of someone wearing shorts and a tee-shirt with the sun above or simply a text alternative of “Very warm”, and instead of 40℉ a picture of someone wearing a jacket with pants, or a text alternative of “Very cold”. Also for something like the humidity index of 90%, there could be a text alternative of “muggy”.

In this example, the author would have the numbers marked up using data-numberfree where the default would show the numeric value but for those needing an alternative representation for numbers would get an associated image or description to be presented instead.

It is important to note that people with dyscalculia are often very good with words, so long text can be better than short numbers.

#### Mild-Moderate Language Impairment / Learning Disability
Those who have a moderate Language Impairment / Learning Disability may have a limited vocabulary so they will only know terms that are in the core vocabulary that they have learned. They also use symbols to represent words and concepts.

So, they may know the word name or last name but have not learned the term "family name". learning new terms is very slow, requiring hours of work. Reading is also very slow so finding the right information can be a barrier. Symbols help people get to the section they need faster.

The ability to personalize a web page and present symbols instead can help users to easily understand the content being provided

Note that some people with language disabilities are good at numbers, so there could be times you want to replace a long string of text with a short number <span data-easylang=">90% of the time this happens"> normally this is expected </span> Note this is the opposite of the numberfree example.

Because reading is so slow some users may also want less content and features on the web page, as per the above use cases.

#### Severe Language Impairment

Those who have a severe speech and physical impairment can use symbols to represent words is their primary means of communication for both consuming and producing information. Some users communicate through the use of symbols, rather than written text, as part of an Augmentative and Alternative Communication (AAC) system. Symbol users face a wide variety of barriers to accessing web content, but one of the main challenges is a lack of standard interoperability or a mechanism for translating the same concept in different symbol sets.

Assuming an author can make it programmatically known that a button sends an email, and based on user preference settings:

The button might then render as an alternative term, and/or furnish an additional tooltip that is understandable by the individual user.
* It could automatically include F1 help that explains the send function in simple terms.
* It could be identified with a keyboard shortcut that is always used for send (Submit).
* In addition, the button could be identified as important and always rendered or rendered in an emphasized form.

Another use-case is the use of Symbols. Some users might have a severe speech and/or physical impairment and communicate using symbols, rather than written text, as part of an Augmentative and Alternative Communication (AAC) system. The use of symbols to represent words is their primary means of communication for both consuming and producing information.

Symbol users face a wide variety of barriers to accessing web content, but one of the main challenges is a lack of standard interoperability between different symbol-sets, or a mechanism for translating how a concept is represented in one symbol-set to how it may be represented in another symbol-set.

An assisted living home authors adult education courses and life-skills content, for example, how to make dinner using a microwave. Even within their core user-base, different users are accustomed to different symbol-sets. The authors need to be able to create content for all their users.

A large banking site wants people to be as autonomous as possible while using their services. They have provided augmented symbol references onto their core services so that the user-interface can be rendered usable for users of symbol-sets, without specifying which symbol-set is being used: they need to programmatically support multiple symbol-sets.
People who know different symbol-sets wish to talk to each other. A government agency is making information sheets about human rights and patient rights and are seeking feedback from impacted users. They add symbols from a common symbol-set to support a majority of different users, but they wish to also support people who use or require different symbols, to enable them to both read the content, as well as edit it.

**TO do: add screen shot of dffent symbols being changes**

It should be noted that users who depend on symbols for daily communication needs often also struggle the most with mistranslations, as they have severe language disabilities. Inferring what was meant by using an incorrect symbol will not be achievable for many users. This rules out relying on machine learning until it is almost error free.

In another use-case, a user has dyscalculia and has difficulty understanding numbers. They struggle with understanding websites that use numbers to convey information. For this reason, the numeric information must also be provided in an alternative format that the user can understand.

The user wishes to get the latest weather report for their city and goes to an online weather site. For the day’s forecast, it shows a high of 95 ℉ and a low of 40 ℉, which is not helpful for this particular user. Allowing this numeric information to be presented instead as an image, symbol, or as written text would benefit the user (i.e. instead of 95 ℉, a picture of someone wearing shorts and a tee-shirt with the sun above or simply a text alternative of “Very warm”, and instead of 40 ℉ a picture of someone wearing a jacket with pants, or a text alternative of “Very cold”).
It is important to note that people with dyscalculia are often very good with words, so long text can be better than short numbers.

Finally, consider someone with autistic spectrum disorder and with a learning disability. They may be a slow reader but find numbers clear and precise. They may go to the same website and find all the word and images unclear and the animations cause cognitive overload. They want the same information with more numbers and less words.

#### Working Memory and Short-term Memory Impairment
Users may have differences in both working and short-term memory. For some users, the duration of working memory may be shorter than the average which is between 10-15 seconds. For some users, the duration of short-term memory may be shorter than the average which is between 15-30 seconds.

Example: Many processes consist of a sequence of separate steps or actions which must be performed by a user to complete a process or workflow. Users must be able to remember completed tasks in order to identify their location in a process. In addition, a user must be able to navigate to completed tasks to make modifications or corrections.

A step Indicator allows an author to define steps within a process or represent an entire user path outside of the context of a defined process, including steps between defined processes into breadcrumbs or linked steps that identify completed tasks. This allows the user to navigate back to completed steps and identify a user's current location in a path.

More examples can be found on Use-cases Wiki page.

More information on persona and user needs can be found in Coga usable document.

The task force understands that making a scalable solution may, therefore, make a solution not useable for the earlier use cases. We may need a multi-phase solution so that the earlier use cases are supported sooner.


## Stakeholder Feedback / Opposition

**To do: remove section?**


[Implementors and other stakeholders may already have publicly stated positions on this work. If you can, list them here with links to evidence as appropriate.]
This document is useful for:

* Content creators who want to accommodate as many users as possible, including AAC users, and people with learning & cognitive disabilities.
* Content creators who want to create adaptable content that meets the users' preferred experience
* Technology developers and providers who want to build technologies that enable more people to use the web effectively
* Developers of symbol languages and related technologies
* Students who wish to develop a new software project that meets a real need
* Policy makers who want to understand what is possible for inclusion
* For early implementations of content we suggest including a link to an extension an implementation that can maximize the benefit for users.


## References & acknowledgements
[Your design will change and be informed by many people; acknowledge them in an ongoing way! It helps build community and, as we only get by through the contributions of many, is only fair.]

[Unless you have a specific reason not to, these should be in alphabetical order.]
The following people contributed to the development of this document.
Bliss
Unsief 
EA
COGA

## A.1 Participants active in the Personalization TF at the time of publication
Thaddeus Cambron (Invited Expert)

Michael Cooper (W3C/MIT)

John Foliot (Deque Systems, Inc.)

Becky Gibson (Knowbility, Inc.)

Charles LaPierre (Benetech)

Roy Ran (W3C/Beihang)

Lisa Seeman (Invited Expert)

Sharon Snider (IBM Corporation)

A.2 Other Personalization TF contributors, commenters, and previously active participants

Joanmarie Diggs (Igalia)

Richard Schwerdtfeger (Knowbility, Inc.)

Jason White (Educational Testing Service)

## A.3 Enabling funders

This publication has been funded in part with U.S. Federal funds from the Health and Human Services, National Institute on 
Disability, Independent Living, and Rehabilitation Research (NIDILRR) under contract number HHSP23301500054C. The content 
of this publication does not necessarily reflect the views or policies of the U.S. Department of Health and Human Services, nor does mention of trade names, commercial products, or organizations imply endorsement by the U.S. Government. Some of the work on this project has also received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No.780529 and 643399.

