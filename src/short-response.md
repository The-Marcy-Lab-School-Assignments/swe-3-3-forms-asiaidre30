# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Your Answer:**

Accesibility means making websites usable for everyone, including people with disabilities. It matters because not all users interact with websites the same way. Labels help by telling users what each input is for and by allowing screen readers to read input descriptions. They also make inputs easier to click and use.

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

**Your Answer:**

The `id` attribute uniquely identifies an input and is used to connect it to a label using the `for` attribute. The `for` attribute tells the label which input it belongs to. The `name` attribut is used when the from is submitted and sends the inputs data to the server. Without a `name`, the data wont be sent.

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

**Your Answer:**

Specific input types tell the browser what kind of data to expect. They add built-in validation, like checking for a valid email or allowing only numbers. They also improve the user experience, especially on mobile devices. This helps prevent user errors.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

**Your Answer:**

A common example is a login form on a website like Gmail. When the form is submitted, the server checks the username and password. If the information is correct, the user is logged in. if not, an error message is shown.
