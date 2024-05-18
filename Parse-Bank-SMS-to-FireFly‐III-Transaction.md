
## Not completed yet 


## Introduction to SMS Parser

The SMS Parser feature in smartMoney automates transaction entries in FireFly-III by:

1. Retrieving new bank transaction SMS notifications from your mobile.
2. Sending the SMS to smartMoney ParseSMS.
3. Detecting if the SMS is an actual bank transaction and ignoring others.
4. Extracting transaction information.
5. Sending the transaction details to the FireFly-III API to record the transaction.

## How Does It Work?

**Process Flow:**

1. **Capture SMS:**
   - An iOS receiver mobile app captures all incoming SMS on your mobile and sends them to your smartMoney server.

2. **Filter Bank Messages:**
   - The smartMoney server filters only the bank messages based on the sender name specified in the `.env` file.

3. **Detect Transactions:**
   - smartMoney checks if the SMS is a bank transaction or a non-transactional notification/advertisement. 
   - If it is a transaction, it sends the SMS to the Parser class.

4. **Parse Transaction:**
   - The Parser class (a PHP class) parses the SMS using regular expressions to extract transaction details such as amount, source, destination, currency, and type.
   - If your bank’s SMS format is not supported, you may need to create a custom Parser class. You can refer to existing Parser classes for guidance.

5. **Send to FireFly-III:**
   - Once parsed, the transaction details are sent to the FireFly-III API to create the transaction entry.

6. **Handle Undetected Transactions:**
   - If the Parser cannot detect transaction details, you can configure it to send the SMS to ChatGPT for information extraction. Note that this may incur ChatGPT usage costs.

7. **Categorize Transactions:**
   - smartMoney attempts to categorize the transaction based on the destination (for withdrawals) or the source (for debits). 
   - If it cannot determine the category, it can send the SMS to ChatGPT for categorization suggestions.

8. **Notifications:**
   - Configure smartMoney to send push notifications to the web app on your mobile, informing you or others (like your family) about new transactions.

## Additional Features

- **Supplementary Credit Cards:**
  - If you use multiple supplementary credit cards, you can set up one account in FireFly-III and configure smartMoney to detect which card was used. This allows sending notifications to specific users while maintaining a single account in FireFly-III.

## Subtopics

1. **Installation and Setup:**
   - Step-by-step guide on installing smartMoney and setting up the SMS Parser feature.

2. **Configuring .env File:**
   - Detailed instructions on how to configure the `.env` file for filtering bank messages.

3. **Creating a Custom Parser Class:**
   - Guidelines and examples for creating a custom Parser class for unsupported banks.

4. **Using ChatGPT for Parsing and Categorization:**
   - How to enable and configure the ChatGPT integration for parsing and categorizing transactions.

5. **Notification Setup:**
   - Instructions on setting up push notifications and configuring recipient settings.

6. **Managing Short accounts in SMS:**
   - Best practices for managing transactions from multiple supplementary credit cards in FireFly-III.

7. **Troubleshooting:**
   - Common issues and solutions for using the SMS Parser feature.


## Installation

## Accounts db

## Parse Class

## ChatGPT

## Expense Account redirection

## Category

## Known bugs
