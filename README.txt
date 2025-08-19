README — Validation Notes

I validated both index.html and contact.html using the W3C HTML Validator (https://validator.w3.org/).

Results:
- No validation errors found.
- 1 warning appeared about the "img" tag self-closing format. 
  Explanation: In HTML5, the <img> tag is a void element and does not require a closing tag. 
  The warning does not affect accessibility or rendering, so it was kept as is.

Accessibility:
- Each page includes a <title>, proper <meta> tags, and lang="en".
- Headings follow correct hierarchy: one <h1> per page, and <h2> for sections.
- Images include descriptive alt text.

Conclusion:
Both HTML files pass validation with no critical errors. 
The minor warning is acceptable and does not break standards compliance.
