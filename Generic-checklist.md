1. No single-letter names are assigned to variables.
2. camelCase for variable and function names: Variables and function names should follow
the camelCase convention.
3. PascalCase for class names: Class names should follow the PascalCase convention.
4. Acronyms are all uppercased in identifiers: Use uppercase for acronyms in variable or
function names (e.g., HTTPResponse, XMLParser)..
5. No long functions: Functions should be short and focused. If a function is becoming too
long, break it down into smaller, reusable functions.
6. No long lines of code: Keep lines short (typically 80–120 characters) for better
readability.
7. No commented-out code: Remove any commented-out code to maintain code
cleanliness.
8. No redundant or duplicated code: Avoid duplicating code. Use reusable functions or
classes to handle repeated logic.
9. Numeric value calculations are preserved while assigning values (e.g., 24 * 60 * 60).
10. No literal values assigned to variables: Avoid directly assigning raw values (like numeric
literals) to variables. Use constants or configuration variables instead.
11. No hardcoded values: Avoid hardcoding values like configuration settings or database
credentials. Use environment variables or configuration files instead.
12. No deep nesting of loops or conditionals.
13. /* ... */ is used for multi-line comments.
14. No long list of function arguments is used. If necessary, pass an array or object instead.
15. Commit messages contain a summary line at the top, including the task ID.
16. Credentials are not stored in the code.
17. External URLs are accessed over https.
18. No unnecessary logs in the code.
19. No direct errors would be part of the source code; all the error messages will be
controlled at a single point with constant literals.
20. All the logs should specify the standard pattern to identify the trace for the log for better
debugging.