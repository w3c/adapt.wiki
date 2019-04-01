## Used to provide alternative content values (Simplification/Explanation)
The intention here is to provide, programmatically, alternative text values, not necessarily on images, but rather on any complex or confusing text values. In fact, the @alt attribute should NOT be invoked here (nor aria-label, arai-labeledby, or aria-describedby), and having a double-concatenated value will be hard to learn and likely rejected by most developers.

* `<span data-numberfree="most">92%</span>`
* `<h1 data-easylang="form to ask for money if you have a disability or if you are ill">Disability claims under CD 356 / US </h1>`
* `It is <span data-literal="raining hard">raining cats and dogs</span>`
* `<button data-explain="press enter to send the email">Tell us today!</button>`

Values Source: [https://w3c.github.io/personalization-semantics/help/index.html#inline](https://w3c.github.io/personalization-semantics/help/index.html#inline)

## Use with action, destination, purpose
### Data Inputs (aka "fields")
Data-inputs (fields) are already programmatically determined by using the `<input>` element, there is no need to redundantly add that information to the new attribute. The new attribute should mirror, as closely as possible (and I would argue *exactly*) the current [WCAG 2.1 Success Criteria 1.3.5](https://www.w3.org/TR/WCAG21/#identify-input-purpose), up-to, and including the [currently published token values](https://www.w3.org/TR/WCAG21/#input-purposes), of which there are currently 53 values. Web authors will have a passing awareness of these already, as they are the tokens also used for @autocomplete, and the new proposed attribute for any form input (`<input>`) will mirror common and known authoring patterns today.

* `<label for="foo">שם</label> <input type="text" id="foo" name="name" data-purpose="name">`
* `<label for="bar">Your Principle Residence</label> <input type="textarea" id="bar" name="address" data-purpose="street-address">`




## Use with symbol

