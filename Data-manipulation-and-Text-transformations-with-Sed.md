# `sed`
Sed = Stream editor.

A stream is a data that travels from:
- One process to another through a pipe.
- One file to another as a redirect.
- One device to another.

Standard Input = Standard Input stream.

Streams are typically textual data.

`sed` performs text transformations on streams.

Examples:
- Substitute some text for other text.
- Remove lines.
- Append text after given lines.
- Insert text before certain lines.

`sed` is used programmatically, not interactively.

Syntax:
```bash
sed 's/search-pattern/replacement-string/flags' file
```
## Substitution
```shell
# 'assistant' replaced with 'assitant to the'
sed 's/assistant/assistant to the/' manager.txt
```
#### Ignore case:
```shell
sed 's/MY WIFE/sed/i' manager.txt
```
#### Replace every match in a line:
```shell
sed 's/MY WIFE/sed/g' manager.txt
```
#### Replace specific match:
```shell
sed 's/MY WIFE/sed/2' manager.txt
```

### `-i`
`sed` does not modify the original file contents by default. You can use `-i` to make `sed` save a backup of the original file, and then modify it:
```shell
sed -i.bak 's/my wife/sed/' love.txt
```

### `-w`
Use `-w` to only modify the lines that were replaced in the file.
```shell
sed 's/love/like/gw like.txt' love.txt
```

### Delimiter
Any character can be used as the delimiter:
```shell
# <- as the delimiter
echo '/home/jason' | sed 's#/home/jason#/export/users/jasonc#'
```

## Remove lines
You can use the `d` sed command to delete a line where the pattern was matched.
```shell
sed 's/This/d' love.txt
```

## Multiple sed commands
You can use `;` or `-e` to separate multiple sed commands for different patterns in one file.
```shell
sed '/^#/d; /^$/d' config 

sed -e '/^#/d' -e s'/^$/d' -e 's/apache/httpd/' config
```

## File of commands
Using `-f` you can specify a file with a set of sed commands to execute:

```txt
# script.sed
/^#/d
/^$/d
s/apache/httpd/
```
```shell
sed -f script.sed config
```

## Addresses
Used to match lines, so only content from those lines gets modified.
With a line number:
```shell
sed '2 s/apache/httpd/' config
```
With a regular expression:
```shell
sed '/Group/ s/apache/httpd/' config
```
Multiple addresses:
```shell
# range 1 - 4
sed '1,4 s/run/executed/' config
```
