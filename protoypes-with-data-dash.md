this page is for protoyping syntax fromm https://raw.githack.com/w3c/personalization-semantics/rewrite-prototype/content/index.html

with data-dash

Note use cases are fully discibed at https://github.com/w3c/personalization-semantics/wiki/Use-cases


## Use with difrent alteritive text
* `<span data-alteritve-numberfree="most">92%</span>`
* `<h1 data-alteritve-easylang="form to ask for money if you have a disability or if you are ill">Disability claims under CD 356 / US </h1>`

or
* `<span data-numberfree="most">92%</span>`
* `<h1 data-easylang="form to ask for money if you have a disability or if you are ill">Disability claims under CD 356 / US </h1>`

(I like this less as it is less clear what it is)

## Use with symbol
* `<img data-map-symbol="http://blisssymbolics.org/refnumber/001" href="mysymb.bmp">`

or

* `<img data-alteritve-symbol="http://blisssymbolics.org/refnumber/001" href="mysymb.bmp">`

or

* `<img data-purpose-symbol="http://blisssymbolics.org/refnumber/001" href="mysymb.bmp">`
or

* `<img data-purpose="http://blisssymbolics.org/refnumber/001" href="mysymb.bmp">`  (overloaded?)


## Use with field, destination and action (purpose )

* `<lable data-field="name">your name</lable>  `
or

* `<lable data-purpose-field="name">your name</lable>`

or 
* `<lable data-purpose="fieldName">your name</lable>` (i dislike this  - it is oveloaded or how the data- is used in the field)

or 
* `<lable data-purpose="Name">your name</lable> `(i dislike this the most - it is oveloaded and authers will put the name attribite on the wrong type of thing)

