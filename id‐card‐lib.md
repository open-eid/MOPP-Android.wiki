Java API for communicating with ID-cards (APDU commands for EstEID v. 3.5 and EstEID v. 3.4).

#### Examples of usages

```java
SmartCardReader smartCardReader = ...;

// returns the right implementation of the Token based on the current card in the reader
Token token = Token.create(smartCardReader);

// read personal data file from the card
PersonalData personalData = token.personalData();

// change PIN1/PIN2/PUK code
try {
    token.changeCode(CodeType.PIN1, "1234".getBytes(), "4321".getBytes());
} catch (CodeVerificationException e) {
    // current code is invalid
}

// change PIN1/PIN2 via PUK code (in case the code is blocked or forgotten)
try {
    token.unblockAndChangeCode("12345678".getBytes(), CodeType.PIN1, "1234".getBytes());
} catch (CodeVerificationException e) {
    // PUK code is invalid
}

// how tries left before code is blocked (0 means the code is blocked)
int retryCounter = token.codeRetryCounter(CodeType.PIN1);

// read certificate from the card
byte[] certificateData = token.certificate(CertificateType.AUTHENTICATION);

// calculate electronic signature with pre-calculated hash
byte[] hash = null;
boolean ecc = true;
try {
    byte[] signedData = token.calculateSignature("12345".getBytes(), hash, ecc);
} catch (CodeVerificationException e) {
    // PIN2 code is invalid
}

// decrypt data
byte[] data = null;
boolean ecc = true;
try {
    byte[] result = token.decrypt("1234".getBytes(), data, ecc);
} catch (CodeVerificationException e) {
    // PIN1 code is invalid
}
```