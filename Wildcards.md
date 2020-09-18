# Sections
- [Introduction](#introduction)
- [Main wildcards](#main-wildcards)
- [Wildcards in shell scripts](#wildcards-in-shell-scripts)

# Introduction

A character or string used for pattern matching. Globbing expands the wildcard pattern into a list of files and / or directories (paths).

Wildcards can be used with most commands.
- `ls`
- `rm`
- `cp`

# Main wildcards

## *
Matches zero or more characters.
Examples:
```bash
*.txt # all files that end on .txt
a*
a*.txt
```

## ?
Matches exactly one character.
Examples:
```bash
?.txt # all files that have one char before .txt
a?
a?.txt
```

## [ ]
Character classes matches any of the characters included between the brackets. Matches exactly one character.
Example:
```bash
can[nt]*
```
- `can`
- `cat`
- `candy`
- `catch`

### Exclusion
Use `[!]` to match any of the characters __not__ included between the brackets. Matches exactly one character.
Example:
```bash
[!aeiou]*
```
- `baseball`
- `cricket`

### Ranges
Use two characters separated by a hyphen to create a range in a character class.
Example:
```bash
[a-g]*
```
Matches all files that start with a, b, c, d, e, f, or g.

```bash
[3-6]*
```
Matches all files that start with 3, 4, 5, or 6.

### Named character classes
- `[[:alpha:]]` - alphabetic characters (letters).
- `[[:alnum:]]` - alphanumeric (letters and digits).
- `[[:digit:]]` - decimal numbers.
- `[[:lower:]]` - only lowercase letters.
- `[[:upper:]]` - only uppercase letters.
- `[[:space:]]` - white spaces.

### Matching wildcard patterns
Use `\` to escape a character, if you want to match a wildcard character.
Example:
```bash
*\?
```
Match all files that end with a question mark.
- `done?`

# Wildcards in shell scripts
Regular command:
```bash
#!/bin/bash

cd /var/www
cp *.html /var/www-just-html
```

In a for loop:
```bash
#!/bin/bash

for FILE in /var/www/*.html
do
    echo "Copying $FILE"
    cp $FILE /var/www-just-html
done
```