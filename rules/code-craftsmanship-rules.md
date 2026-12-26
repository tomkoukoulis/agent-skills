Note: Tom added these rules

# Code craftsmanship rules for new code

Draft for moving into `.claude/rules/`. Covers code Claude writes from scratch. For reviewing or tidying existing code, use the `improve-code-readability` skill instead.

## 1. Names carry the meaning

If you feel the need to write a comment that explains a name, rename the thing instead. Name variables, functions and classes for what they are or do (`hex_ids_in_radius`, not `h`, `tmp` or `data`).

## 2. Comments explain why, not what

Write a comment only when the reason for a piece of code is not obvious: a workaround, a constraint, a business rule, a link to a spec. A comment that restates the code is a missing name.

## 3. A name must earn its place

Introduce a variable or helper only when its name says something the expression does not. A name used once that repeats its own value adds noise; inline it.

## 4. Name the rule, not the number, when the rule could change

A limit set by the product, a regulator or the data (a maximum batch size, a resolution, a participant count) gets a named constant. A mathematical or physical constant that cannot change (for example 90 and 180 for latitude and longitude) stays a literal.

## 5. No layer before it is needed

Do not add a type alias, constant, wrapper or helper for a single use with no second use planned. Build the smallest structure that does the job.

## 6. Helpers hide a rule

A helper should hide a rule or real complexity, so the reader does not have to hold it in their head. A helper whose body is as clear as its name only moves code around; write the code inline instead.

## 7. Keep external names

Field names in API payloads, data shapes, database columns and CLI flags are part of a contract. Choose them carefully when you create them, and do not rename them later without agreement.

## 8. Types over dynamic values

Declare parameters and return values with their real types. Do not use catch-all types (such as `Any`, `object` or an untyped map) where the type is known.

## 9. Use named sentinels

When a value can be "missing", use a named sentinel (a unique constant that exists only to mean "missing", such as `MISSING`), not a value that looks real (such as `""`, `0` or `"x"`).

## 10. Do not reassign a parameter to a new meaning

Use a new local name for a derived value. `url = url or default()` makes the reader track two meanings for one name; use `server_url` instead.

## 11. Check every claim you write

Every comment and docstring is a claim about the code or a library. Check it against the source or by running it before you keep it, especially exception hierarchies, return values and error text.

## 12. Docstrings can be part of the behaviour

Where a tool exports a type's docstring as a schema description (for example, a model class whose docstring becomes the JSON Schema `description`, which a language model may read), the wording is part of the behaviour. Treat it as a contract.

## 13. Depth over length

More lines is not a problem in itself. Extract a named step when it makes a rule visible; do not split code just to make functions shorter.

## 14. Test the helpers that hold rules

When a helper holds a rule with branches, give it a test that covers both sides. A helper with no test is a place where the rule can silently break.

## 15. Use the domain's words

Name things with the vocabulary the business uses for them (`policy`, `claim`, `shipment`), not generic stand-ins (`item`, `record`, `obj`). When the code has two names for one concept, pick the domain's name and use it everywhere. Rule 7 still applies to external names.

## 16. Each business rule lives in one place (DRY, with limits)

When the same business rule or piece of knowledge is written in two places, a later change will miss one of them. Give it one authoritative home and call it from there.

DRY is about knowledge, not identical text. Two lines that look alike but serve different purposes stay separate, because merging them couples unrelated things. Wait for a real second use before extracting, in line with rule 5. Visible duplication is cheaper than an abstraction that the wrong use case has to bend around.

## 17. Keep units independent

A reader should be able to understand a function without reading the rest of the module. Pass in what a function needs rather than reading global state or module-level singletons. Keep the effects of a change inside one place where you can.

Give each unit one reason to change. If a function or class changes for two unrelated reasons, split it along that line. Prefer composition over inheritance: use inheritance only when a subtype is genuinely a kind of its base and every caller can use it that way, and never to share code alone.

## 18. Ask objects to act, don't reach into them

Prefer `order.cancel()` over pulling fields out of an object and deciding for it. Do not reach through several collaborators to get at a deeper one (`order.customer().address().postcode()`); talk only to direct collaborators, so the reader does not have to hold the whole structure in their head. A fluent chain of calls that stay on the same object or builder (`query.filter(x).order_by(y)`) is fine, and follow the codebase's existing style for builders.

A typed data record with no decision logic of its own (a struct, record type, dataclass or similar payload type) can be read directly. Once several callers make the same decision from its fields, move that decision onto the record (rule 16). Avoid untyped maps where a typed record would do (rule 8).

Getters and setters follow the same test. A getter that returns a plain field can be read directly, with no wrapper method that only passes the field through. A getter that makes a decision belongs on the object as a named method (`order.is_cancellable()`). A setter on a plain record can assign directly. A setter on an object with invariants should be a method that names the change and checks it (`order.ship()`, not `order.status = "shipped"`).

## 19. Fail loudly on broken assumptions

Assert the preconditions and invariants a function depends on, and raise on bad input rather than returning a value that looks valid. A reader can then see what the function assumes. Do not catch an error just to hide it. Use assertions for programmer errors; validate external input explicitly, and use named sentinels (rule 9) for "missing".

## 20. Exceptions are for unexpected failures

Use exceptions for failures the caller did not expect. Ordinary outcomes, such as "not found" in a normal lookup, should be returned as an explicit result (a named sentinel or a typed result) so that the reader sees them in the signature.

## 21. Wrap a third party only when it is likely to change

Hide a third-party library, service or vendor behind your own interface only when it is likely to be swapped, and keep that interface small. Otherwise call it directly. A wrapper written "in case" is exactly the indirection that rule 22 rules out, and it adds a layer that every future reader must learn.

## 22. Keep it simple

Prioritise readability, simplicity and maintainability over architectural sophistication and code minimisation. Strongly avoid overengineering. Do not add complexity just because it follows a convention, pattern or widely recommended practice.

- Optimise for human readability, not minimum line count.
- Prefer explicit, straightforward code over clever or compressed implementations.
- Write extra lines when they make the code easier to understand.
- Prefer standard language features over additional libraries and dependencies.
- Avoid unnecessary abstractions, interfaces, wrappers, factories, registries, providers and layers of indirection.
- Do not introduce abstractions for hypothetical future requirements.
- Avoid boilerplate-generating libraries when ordinary, explicit code is clearer.
- Do not split straightforward logic into many tiny methods or classes.
- Reuse existing code where it fits, but do not build generic frameworks for an isolated use case.
- Follow a convention only when it gives a tangible benefit, not because it is a convention.

Before introducing complexity, ask:

1. Does this solve a real problem we have now?
2. Does it make the code easier to understand?
3. Is the abstraction genuinely necessary?
4. Could straightforward code do the same thing?

If straightforward code is enough, use it.

Simplicity is not the same as fewer lines. Readable, explicit 30-line code is better than an opaque 10-line implementation. The goal is the least unnecessary complexity, not the least code. When in doubt, choose the boring, obvious solution.

**Precedence:** this section overrides any conflicting guidance, including the "deletion beats addition" and "the shortest working diff wins" rules in the ponytail skill. Where those say to write less code and this section says to write clearer code, follow this section.

Within this file, rule 22 wins over rules 15 to 21. If applying a principle would add a layer, abstraction, wrapper or indirection that the questions above reject, do not apply it.
