# Getting started 

## How it works

The solution architecture consists  of 2 parts


1. **Web developers** HTML and other documents add supporting syntax that provides the extra information, help and context, The latest working draft of the semantics is at https://w3c.github.io/personalization-semantics/ and the work in progress is at https://w3c.github.io/personalization-semantics/. You can see an example page that is marked up using the semantics at: https://w3c.github.io/personalization-semantics/ or http://accessibility.athena-ict.com/personlization.shtml

For example:  ``<button aui-action="undo" >Revert</button>``

2. **User agents** such as browser extensions and assistive technology  that use the syntax to manipulate the content to meet the user’s need. 
 * The user agent may also use User preferences for different interface options – either for the individual or as a popular “skin” 

 * The web author can also include an open source script that enables the personization for the user such as https://github.com/ayelet-seeman/coga.personalisation 

Example implementations are available at https://github.com/w3c/personalization-semantics/wiki/Implementations-of-Semantics


## About Personalization 
Personalization can enable us to really meet the individual user’s needs. 
Some users need extra support which we can support with minimal effort from the user via personalization. This can include: 
* Familiar symbols and graphics that the user knows
* Tool tips ;
* Language they understand such as literal language or common terms;
* Less features and options to the optimum number for the individual user;
* Keyboard short cuts that are familiar to the user.
* Widgets for help

Personalization works by having user preferences and a series of open source adaptive widgets that can supply the user with the extra support they need with minimum work for the author. It also enables to keep their original design in tack, whilst enabling a personalized experiences for different users.
We need personalization because: 
* Sometimes user needs conflict ;
* Learning new designs, patterns and widgets can be confusing - we want to allow users use widgets they already know;
* Extra support can be annoying to people who do not need it ;
* Making content predictable is necessary for accessibility for some people but can often be considered boring design for other users;
* Ability to change levels of complexity and simplify the content is important as people skills improve or decrease over time or context. 

In another use-case we would like to see interoperable symbol set codes for non-verbal people. Products for people who are non-vocal often use symbols to help users communicate. 
These symbols are in fact peoples language. Unfortunately, many of these symbols are both subject to copy write and are not interoperable. That means end-users can only use one device, and can-not use apps or AT from a different company. An open set of references for symbol codes for these symbol sets however, could be interoperable. That means the end user could use an open source symbol set or buy the symbols and use them across different devices or applications. Symbols could still be proprietary but they would also be interoperable.

