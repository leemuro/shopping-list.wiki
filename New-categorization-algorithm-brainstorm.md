## Match Score Concept
* Matches get a score in pts
* Each word match = 1 pt
* Highest scoring category (or categories if a tie) wins

## Wildcards
* Lets you put a wildcard word in a matcher that is usually accompanied by something
    * "* dressing" would match "ranch dressing" and "poppyseed dressing"
    * wildcard = 1pt, dressing = 1pt
* lets you define higher score matchers over just "dressing"
    * "raspberry dressing" would now only match the "Salad Dressings/Condiments" category and not produce
* could possibly eliminate a lot of excludes in other categories
    * ex: "canned *" would now eliminate the need for "canned" as an exclusion in a lot of categories

## Implementation
* replace * in matchers with (.*) on the fly
    * allows regex to do the work but users still use just a simple *
* make itemMatches return the score, not a bool
* update categorizeItem to store off a .reduce result that is the scored results, pull out the highest as the final result