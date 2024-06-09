When a message that has been encoded using the emojinguistics scheme is received, it must be decoded through the following steps:

1. If the message is **known to be enciphered** to the recipient using a UTF-8 based [one-time pad](https://en.wikipedia.org/wiki/One-time_pad), then it should be decrypted first.
2. If any subjects are codewords, translate them to their natural language cryptonyms. Do the same for any code phrases (emoji pairs or triples).
3. Interpret any emojis that do not map to a cryptonym or code phrase according to remaining markings.