# 02. Comparison of Zero-Shot and Few-Shot Prompts

## 1. Zero-Shot Prompt

The model is given instructions without any examples.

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

## 2. Few-Shot Prompt

The model is given a few examples before classifying the same five test tickets.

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

Now classify the following five test tickets:

T01: I cannot log in to my account even after entering the correct password.
T02: My payment was deducted, but the order was not placed.
T03: The application crashes whenever I try to open it.
T04: I received a damaged product. I want a replacement.
T05: I want to know how to change my registered email address.

Provide the ticket ID and predicted category.
```

## 3. Comparison

Both prompts use the same five test tickets. Only the prompting technique is changed.

**Model and generation settings are kept fixed** during both tests.

