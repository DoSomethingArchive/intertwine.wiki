### How to test the game configuration
1. Using the content doc, create a matrix listing the correct choices / paths at a given point. Expand the matrix, with rows for user choices and columns for levels / expected result. Give the user choice-paths a varied number of correct answers per path.
2. Using test phones, play the game according to those paths. 
3. Confirm that you receive the end-level and end-game outcomes that you expect. 

## TROUBLESHOOTING

### When testing, a user does not receive the expected end level message. 
Confirm that the passage documents have the right boolean flag for the field **"Is this an individual success path?"** Additionally, each end level user choice (for example, the L1AA, L1AB, L1BA, or L1BB nodes) needs to be connected via twine links to the group end level passage that corresponds to the correctness/incorrectness of that choice. 
For example, if L1AA is **not** an individual success path, it needs to contain text which links it to the `END-LEVEL1-GROUP-FAILURE` passage. For example, the L1AA node would contain text like: 
```
Drat. You used Scotch tape to pick up prints on the knob, but there's too many to find conclusive evidence. (Wait to see if the other Sleuthers [[earned a clue|END-LEVEL1-GROUP-FAILURE]]!)
```