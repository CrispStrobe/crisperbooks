# 0.1.1

- Portable reader: contents entries and in-book links now jump to their
  fragment after an asynchronous chapter build. Anchor targets are declared by
  the prepared chapter, retried while the HTML widget builds, and only then
  fall back to the stored reading fraction.
- Browser acceptance covers a deep contents target and an in-book `#fragment`
  link in a long chapter.

# 0.1.0

Initial extraction of reusable reader/editor packages, bounded edit sessions, portable reader and reading-data codecs from CrispCloud. Publication is deferred until release qualification.
