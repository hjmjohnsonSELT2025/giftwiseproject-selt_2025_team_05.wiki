# Rules and Standards
Here is a list of rules, standards, and conventions that the team follows. For the majority of time, these rules should be explicitly followed. However, there can be exceptions as long as one ensures that the rest of the team is made aware ahead of time.

## Branching
* Always work off of the main branch
    * I.e, create _feature_ branches
* Open PR from the feature branch into main

## Merging

NEW RULES (applying from 11-12-25 onward):
* Merge _feature_ branches into _main_
* Must have a minimum of 1 approval (besides the issuer) to merge a branch
   * (Two is recommended)
* All tests must pass in order to merge
* When merging, select the 'Squash and Merge' option
   * When relevant, title the commit following the convention '[FEATURE] What The Feature Is...'


OLD:
* Only merge _feature_ branches into _develop_
* At the end of the sprint, merge _develop_ into _main_

## Code Coverage
* Additions and changes to functionality must be accompanied by a relevant suite of bdd and unit tests
* Aim to maintain ~90% coverage for each relevant file
