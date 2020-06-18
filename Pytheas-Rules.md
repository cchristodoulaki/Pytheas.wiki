# Pytheas Rule Set

## Column Rules
### Data
TODO
### Not Data
TODO
## Line Rules
### Data
TODO
### Not Data 
TODO

#### Group: Symbols

1. METADATA_LIKE_ROW	

The first value on a line starts and ends with parenthesis, and all other cells are empty

Example:
```
```

2. UP_TO_FIRST_COLUMN_COMPLETE_CONSISTENTLY	
From beginning of processing up to (and including) this line, all lines have at most the first cell value non-empty

Example:
```
```
3. STARTS_WITH_NULL

First cell of the line is empty

Example:
```
```
4. NO_SUMMARY_BELOW	

Lines exist below but no column forms a pattern

Example:
```
```