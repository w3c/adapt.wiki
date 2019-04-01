## Used to provide alternative content values (Simplification/Explanation)
The intention here is to provide, programmatically, alternative text values, not necessarily on images, but rather on any complex or confusing text values. In fact, the @alt attribute should NOT be invoked here (nor aria-label, arai-labeledby, or aria-describedby), and having a double-concatenated value will be hard to learn and likely rejected by most developers.

* `<span data-numberfree="most">92%</span>`
* `<h1 data-easylang="form to ask for money if you have a disability or if you are ill">Disability claims under CD 356 / US </h1>`
* `It is <span data-literal="raining hard">raining cats and dogs</span>`
* `<button data-explain="press enter to send the email">Tell us today!</button>`

Values Source: [https://w3c.github.io/personalization-semantics/help/index.html#inline](https://w3c.github.io/personalization-semantics/help/index.html#inline)

## Use with action, destination, purpose
### Data Inputs (aka "fields")
Data-inputs (fields) are already programmatically determined by using the `<input>` element, there is no need to redundantly add that information to the new attribute. The new attribute should mirror, as closely as possible (and I would argue *exactly*) the current [WCAG 2.1 Success Criteria 1.3.5](https://www.w3.org/TR/WCAG21/#identify-input-purpose)


## Use with symbol

