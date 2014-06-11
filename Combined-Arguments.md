# Combining Arguments

## Example
Rather than combining, as was done in older versions, only one command may be run per line.  You may chain together as many lines as you like, separated by `;` or `&&` (or whatever your shell allows).

	curator delete --older-than 30 ; curator bloom --older-than 1 ; curator optimize --older-than 2
