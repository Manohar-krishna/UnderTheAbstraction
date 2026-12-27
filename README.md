# UnderTheAbstraction

> Understand programming concepts by uncovering what each abstraction hides.

Variables hide memory, function calls hide control flow, and files hide storage operations. What happens underneath?

## The method

Use three perspectives to make a prediction. Then trace the behavior through the layers

<p align="center">
  <img src="assets/method.svg" width="680" alt="The Method">
</p>

### Follow the operation down through the layers

Python's `write(b"cat")` can return `3` while the operating system still reports an empty file. Where are the bytes?

Like letters in an outbox, the bytes can wait in a buffer. `flush()` passes them to the operating system. File size alone cannot prove they would survive a power loss.

## Explore the examples

- [Variables](examples/variables/README.md) — What changes when two names share a list?
- [Functions](examples/functions/README.md) — Where does a recursive call pause?
- [Objects](examples/objects/README.md) — How does a range represent a million numbers?
- [Files](examples/files/README.md) — When does a write change the file size?
- [Bytecode](examples/bytecode/README.md) — Where did the multiplication in `60 * 60` go?


## Principles

1. Start with the abstraction.
2. Identify what it hides.
3. Build a mental model.
4. Separate analogy from mechanism.
5. Reveal one layer at a time.
6. Test predictions with experiments.
7. Connect observations across layers.

> Start with the abstraction. Model it. Question it. Peel it apart. Understand what lies beneath.
