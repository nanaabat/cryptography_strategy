# Contributing

Thanks for looking at this project. It is a small Java Swing program from a
software-design course: one window, three ciphers, and the Strategy pattern
holding them together. Fixes, clearer tests, and new ciphers are all welcome.

## Setup

- JDK 21 (the Gradle toolchain asks for 21)
- Git

The wrapper in this repository downloads the right Gradle version.

```bash
./gradlew test
./gradlew run
```

`./gradlew run` opens the window. Plain text goes in the top box, the key is
an integer, and Encrypt / Decrypt use whichever algorithm is selected in the
menu.

## Tests

Tests are JUnit 5 and live in `src/test/java/encryption`. They cover Copy,
Caesar, Scytale, and the GUI methods that dispatch to those algorithms.

```bash
./gradlew test
```

Reports are written to `build/reports/tests/test/index.html`.

Please add or update a test when you change how a cipher treats a key, a
space, or padding. The existing expectations are the specification for the
current behavior.

## Pull requests

1. Fork the repository and create a branch.
2. Keep the change focused. Cipher math, build setup, and documentation can
   be separate changes when they are easier to review that way.
3. Run `./gradlew test` and make sure it passes.
4. Do not commit `bin/`, `build/`, `.gradle/`, or `*.class`. Those are build
   output; `.gitignore` already excludes them.
5. Open a pull request that says what changed and how you checked it.

## Style

Match the code around your edit. The algorithms implement
`EncryptionAlgorithm`: `encrypt(String text, int key)` and
`decrypt(String text, int key)`. A new cipher should be another class that
implements that interface, plus a menu entry in `CryptographyGUI`, plus tests.

Comments should say what a step is doing when the loop is not obvious (the
Scytale grid is a good example). They do not need to restate the method name.

## Ideas

- **Vigenère.** Shift each letter by a different amount, taken from a keyword
  that repeats across the message (`KEYKEYKEY...`). The interesting design
  question is the key: the strategy interface takes an `int`, and a Vigenère
  key is a word. You might add a `String` key, or keep the `int` for Caesar
  and Scytale and give Vigenère its own method. Wrap inside `A–Z` / `a–z` and
  leave spaces alone if you want the classic version.
- **Alphabet wrap for Caesar.** The classic cipher rotates inside the
  alphabet. This one adds the key to the character's code point and does not
  wrap, so a space can become `#`. Wrapping at 255, which the original course
  handout described, is a smaller change that still shifts every character.
- **Scytale row count.** Decryption computes the row count with integer
  division before `Math.ceil`, so a ciphertext whose length is not a multiple
  of the key does not rebuild the grid. Ciphertexts produced by `encrypt` are
  padded, which hides the problem. Using `(text.length() + key - 1) / key`
  would match encryption.
- **A real strategy field.** The window currently branches on the menu name.
  Storing an `EncryptionAlgorithm` and calling it directly is the textbook
  shape of this pattern.
- **Key checks.** Scytale with a key less than 1 divides by zero. Reject that
  in the window before calling the algorithm.
- **Strip padding on decrypt.** Scytale pads the last row with spaces, and
  those spaces come back on decrypt. Trimming only the padding, without
  eating spaces that were in the message, needs a length you remember or a
  padding rule you can detect.

## Course handout

`docs/program4.pdf` is the original CS 225 assignment. Read it for the
Strategy-pattern goal. This repository's tests describe the behavior the code
actually has.
