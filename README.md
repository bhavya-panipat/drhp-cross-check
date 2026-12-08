# DRHP cross-check

*A showcase of a private project. The code isn't public yet.*

## The problem

A draft IPO filing in India (a DRHP, filed with SEBI) runs to hundreds of pages. The same figure, such as revenue, a loan balance or a share count, can appear in a dozen places. The rules the company must meet are spread across many sections.

Mistakes in it are usually small and easy to miss: a total that doesn't add up, or a number copied wrongly between two tables. Finding them by hand is slow, and each one missed can become a question from the regulator later.

## The approach

- **Check the filing two ways:** against the SEBI rules it must meet, and against its own numbers.
- **No AI in the checks.** Every finding is plain arithmetic on numbers read from the document, so anyone can reproduce it.
- **Cite every number** with the page it came from.
- **Refuse rather than guess.** If something can't be read reliably, it's reported as "could not be checked", never flagged on a guess.
- **Ask questions, don't accuse.** A difference can have a legitimate reason, so each finding is written as a question for the reviewer to put to the company.

*Not legal or investment advice.*
