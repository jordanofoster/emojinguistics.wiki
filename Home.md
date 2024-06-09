Emojinguistics is a pictogram-based encoding scheme that intends to limit stylometry of communications through standardization of language - ideally, there should be close to one way that something can be communicated in the scheme.

The scheme makes some assumptions about the communications channel being used. For secure communications, the typical requirements are as follows:

1. The *content* (plaintext) of a given message should be unreadable to unintended recipients.
2. The *meaning* of a given message should be inaccessible to unintended recipients.
3. Eavesdroppers should be unable to tell that there is a connection between the communicating parties and thus cannot perform traffic analysis.
4. Persons other than the communicating parties should not be aware of the existence of the communications channel.

For stylometry to be even considerable for the purposes of attribution, we note that (4) and (1) cannot be true. The author of a given message can be determined without a strict link between sender and recipient ('broadcast' style messages come to mind, as would be communicated by authors, bloggers, etc).

Thus, we make the following assumptions:

- A given adversary is **aware** of a communications channel and is monitoring and interdicting messages in real-time.
- Messages can be identified as coming from a specific endpoint, whether the identity is singular ('pseudonymous') or shared ('anonymous').
- The adversary knows that the message is encoded using the emojingustics scheme, and has access to the plaintext of said message.