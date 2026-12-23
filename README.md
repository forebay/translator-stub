# translator-stub

Old Java example of a message format translator; it is being replaced.

It is the smallest translator there was, kept as a pattern for others.

## State

Its tests pass, but nobody develops it further, and nothing new should start from it. Translators are to become ordinary
plugins; to write a plugin today, start from [plugin-stub](https://github.com/forebay/plugin-stub).

## What is in here

- `stub/` holds the example in Java.
- `teavm-stub/` turns it into JavaScript, and `src/` wraps that for TypeScript.

## Build and test

You need Node.js 20 or newer and a Java 17 JDK.

```
npm ci
npm test
./gradlew check
```

## License

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
