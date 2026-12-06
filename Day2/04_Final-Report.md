# 04. Final Report – Support Ticket Classifier

## 1. Zero-Shot Prompt

The model classifies customer support tickets without using any examples.

```text
Classify the following customer support tickets into suitable categories.

Categories:
Login Issue, Payment Issue, Technical Issue,
Refund/Replacement, Account Support.

T01: I cannot log in to my account even after entering the correct password.
T02: My payment was deducted, but the order was not placed.
T03: The application crashes whenever I try to open it.
T04: I received a damaged product. I want a replacement.
T05: I want to know how to change my registered email address.

Provide the ticket ID and predicted category.
```

**Zero-Shot Routing Score:** ___ / 5

## 2. Few-Shot Prompt

The model is given examples before classifying the test tickets.

```text
Classify customer support tickets using the given examples.

Examples:

Ticket: I forgot my password and cannot log in.
Label: Login Issue

Ticket: Money was deducted but the transaction failed.
Label: Payment Issue

Ticket: My application is not opening.
Label: Technical Issue

Ticket: I received a broken item.
Label: Refund/Replacement

Ticket: I want to update my account details.
Label: Account Support

Now classify these five test tickets:

T01: I cannot log in to my account even after entering the correct password.
T02: My payment was deducted, but the order was not placed.
T03: The application crashes whenever I try to open it.
T04: I received a damaged product. I want a replacement.
T05: I want to know how to change my registered email address.

Provide the ticket ID and predicted category.
```

**Few-Shot Routing Score:** ___ / 5

## 3. JSON Testing Score

**Valid JSON Responses:** ___ / 5

## 4. Limitation

The model may sometimes assign an incorrect category when a customer ticket contains unclear or ambiguous information.

## 5. Conclusion

Zero-shot and few-shot prompting techniques were compared using five fictional customer support tickets. JSON output was also tested to check whether the results followed a structured format.