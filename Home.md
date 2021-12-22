Welcome to the uncertainfutures.github.io wiki!

Contributions to uncertainfutures.github.io are welcome.

We encourage contributions to be made directly via Github “[Pull requests](https://github.com/uncertainfutures/uncertainfutures.github.io/pulls)”. [Issues](https://github.com/uncertainfutures/uncertainfutures.github.io/issues) can also be added to the Github repository, and review processes may be discussed outside of Github in some circumstances.

A design pattern approach is used to structure the website, which involves decomposing a problem situation into design elements, making links between elements explicit, and encouraging users to mix and match components to form their own understanding of the tools available. Each page therefore follows a strict structure.

We distinguish between three types of pages:
- Theory, including concepts and named methods
- Tools, primarily referring to software packages
- Examples, including both general problems, and specific case studies

To edit an existing page, find the corresponding file in the folders:
- [_theory](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_theory/)
- [_tools](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_tools/)
- [_examples](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_examples/)

Each page is rendered using the `layout` specified at the top of the file (defined in the folder [_layouts](https://github.com/uncertainfutures/uncertainfutures.github.io/tree/master/_layouts)). There are 6 key layouts:
- [concept](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_layouts/concept.html)
- [problem](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_layouts/problem.html) and [case-study](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_layouts/case-study.html)
- [tool](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_layouts/tool.html)
- [redirected](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_layouts/redirected.html), which appears as an excerpt in the list of pages, but redirects to another page
- [under-construction](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_layouts/under-construction.md), which only shows an excerpt, even if the file contains other content (assumed to be incomplete)

To create a new page, create a new file in the corresponding folder using one of the existing templates:
- [theory1.md](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_theory/theory1.md)
- [tool-1.md](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_tools/tool-1.md)
- [problem-1.md](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_examples/problem-1.md)
- [case-study-1.md](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_examples/case-study-1.md)
- [template-under-construction.md](https://github.com/uncertainfutures/uncertainfutures.github.io/blob/master/_theory/template-under-construction.md)

Content is structured in the YAML language, and otherwise written in HTML. 

A page can be tested locally using `jekyll serve`.

The preferred style is concise plain language wherever possible, with short paragraphs. Figures are encouraged and added to the [images](https://github.com/uncertainfutures/uncertainfutures.github.io/tree/master/images) folder. Links to other key concepts are encouraged, but the aim is to provide a targeted reference resource on decision making in the face of multiple plausible futures rather than comprehensive coverage of literature and related concepts.

If in doubt, plain text under each heading in the template can be easily edited - don't feel obliged to get it right the first time.