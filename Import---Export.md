# Exporting data
## GnuCash
With [this project](https://framagit.org/Glandos/ihategnucash) you can import a project into your GnuCash SQL file. The whole project will be available as one transaction, and each bill will be matched into a split of this transaction. In this way, the transaction can be matched using your bank account operation log.
The program will ask for an account for each bill, with some help (readline autocomplete, best matches based on description and history).