# Cryptography Strategy

A Swing program that encrypts and decrypts a message with three interchangeable algorithms: Caesar, Scytale, and Copy. They share one interface, `EncryptionAlgorithm`, and the window chooses one from a menu. That split is the Strategy pattern. The project is coursework from CS 225 (Program 4); the original handout is in [`docs/program4.pdf`](docs/program4.pdf).

![The Cryptography window after encrypting with the Caesar cipher](docs/gui.png)

Caesar cipher, key 3. `Meet me at the river` becomes `Phhw#ph#dw#wkh#ulyhu`. The `#` characters are the spaces: a space is three places later in the character set.

## The ciphers

### Caesar

A substitution cipher. Each character is replaced by the character a fixed distance away, and that distance is the key. Caesar is supposed to have used a shift of three.

This program shifts every character, letters and the rest, by adding the key to the character's numeric code. Decrypting subtracts the same key. The shift can leave the alphabet and land on punctuation or a symbol.

```
plain     h   e   l   l   o
code    104 101 108 108 111
+ 3     107 104 111 111 114
cipher    k   h   o   o   r
```

`hello` with key 3 is `khoor`. A space is code 32, and 32 + 3 is 35, which is `#`. That is the sentence in the screenshot.

### Scytale

A transposition cipher. The letters stay the same and change places. Spartan use of it was physical: wind a strip around a rod, write along the rod, then unwind the strip. The writing is readable again on a rod of the same thickness. The thickness is the key.

Here the key is the number of columns. The message is written across the rows. The last row is filled with spaces so every column is the same height, and the ciphertext is those columns read top to bottom.

`A third algorithm` with 6 columns:

```
A [ ] t  h  i  r
d [ ] a  l  g  o
r  i  t  h  m [ ]
```

`[ ]` is a space. Down the columns that is `Adr`, then two spaces and `i`, then `tathlhigmro` and a final space:

```
Adr  itathlhigmro 
```

Decrypt fills the columns again and reads across the rows. The padding space is still there, so this example comes back as `A third algorithm ` with one trailing space.

### Copy

Copy returns the text unchanged. The key is ignored. The menu starts on Copy, so the window has a working algorithm before anyone picks one. It is the smallest object that still implements the interface.

## How the pieces fit

```
EncryptionAlgorithm
    encrypt(text, key)
    decrypt(text, key)
            ^
            |
     +------+------+
     |      |      |
   Copy  Caesar  Scytale

CryptographyGUI
    menu name  -->  the class for that name
```

`selectEncryption` stores the menu name. `encryptWithKey` and `decryptWithKey` call Copy, Caesar, or Scytale for that name. Encrypt and Decrypt read the key as an integer. Anything else produces the message `Enter a number for the key.`

## Requirements

- JDK 21
- A desktop, if you want the window. The tests run without a display.

The wrapper in this repository downloads Gradle 9.9.3.

## Build and run

```bash
./gradlew run
```

Or pack a jar and start that:

```bash
./gradlew jar
java -jar build/libs/cryptography-strategy-1.0.0.jar
```

Put the message in Plain text, choose an algorithm, type an integer key, and click Encrypt. The result is written into Cipher text. Ciphertext in the bottom box, Decrypt, and the same key, reverses it.

On Windows the wrapper command is `gradlew.bat`.

## Tests

```bash
./gradlew test
```

Seventeen JUnit 5 tests cover Caesar, Scytale, Copy, and the window methods that forward to them. The HTML report is written to `build/reports/tests/test/index.html`.

The window tests build the Swing panel headless (`java.awt.headless=true`).

## Layout

```
src/main/java/encryption/    interface, three ciphers, window
src/test/java/encryption/    JUnit 5 tests
docs/gui.png                 screenshot above
docs/program4.pdf            course handout
```

Eclipse class files used to be committed in `bin/`. That directory is build output. `.gitignore` excludes `bin/`, `build/`, and `.gradle/`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Branch from `main`, run `./gradlew test`, and leave class files out of the commit.

A natural next cipher is **Vigenère**: a keyword repeats across the message, and each letter is shifted by the letter of the keyword in that position (`K` by 10, `E` by 4, `Y` by 24, then the word starts again). The classic version wraps inside `A–Z` and skips spaces. The design snag in this code is the key. `EncryptionAlgorithm` takes an `int`, and a Vigenère key is a word.

Other small gaps, if you want them:

- Caesar could wrap inside `A–Z` / `a–z`, or at character 255, which is what the handout described. The tests expect the raw shift this code does now.
- Scytale decryption computes its row count with integer division and then calls `Math.ceil` on that already-truncated value. Encryption pads to a multiple of the key, so the current tests never notice. A ciphertext that is not a multiple of the key rebuilds the wrong grid.
- The window could keep an `EncryptionAlgorithm` instead of branching on the menu string.
- A Scytale key below 1 is used as a divisor. The window could reject it before it gets that far.

## License

[MIT](LICENSE). Copyright 2020 Nana Aba Turkson.
