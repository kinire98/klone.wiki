# Exclusions
When you use this utility and you want to backup big folders, you probably want to skip certain files, that are too big or that can be generated later, for example, the `*.class` files for a java project or the `/target` directory in rust projects, in a similar way a .gitignore file works. This is the reason that exclusions were added to the utility.  
To see, add and remove exclusions there are the `-l`, `-e` and `-r` flags.  
## `-l` flags
With this flag (`--list-exclusions`, long option) the program will show you what exclusions are added currently, like this:  
```
1 -> *.class
2 -> */target
3 -> *.o
4 -> */vmware
```
## `-e` flag
To add an exclusion use the `-e`/`--exclude` flag. When executed it will ask you to write the exclusion you want to add. The exclusions are similar to the ones that git uses with .gitignore:
1. `?` -> matches with any single character.  
2. `*` -> matches any sequence of characters, even empty ones.  
3. `**` -> matches with current directory and every subdirectory. This must be used on its own. `a**` or `**b` are invalid.  
4. `[...]` -> matches any character inside the brackets. Character sequences can also be specified, for example, `[0-9]`, will match with any character between 0 and 9 inclusive. An unclosed bracket is invalid.  
5. `[!...]` -> negation of the previous.  

For a better reference see [glob Pattern struct documentation](https://docs.rs/glob/latest/glob/struct.Pattern.html)

## `-r` flag
To delete an exclusion use the `-r`/`--remove-exclusion` flag. Similar to the `-e` flag it will ask you to enter the exclusion you want to delete (remember to run `klone -l` to see all the exclusions). It must match entirely with the exclusion you want to add. When deleted it will output the remaining exclusions.  
## Windows note  
If you use the app in Windows you'll see that the app has the `.git`, `*.o`, `*.bin` and `*.lock` exclusions added by default. This is because Windows gives an error when trying to access these kind of files. These are the ones that gave me a fail, maybe there are more of them. If you find any, please open an issue with the extension of the file that was trying to be copied