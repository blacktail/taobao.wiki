## javascript coding style

In order to improve the development process in our project, we need to follow some common rules in coding. The following list is not exhaustive so will be updated regularly.

### Use tabs for code indenting

Everyone may have a different preference on the number of spaces a code indentation should take. I personally like 2 spaces per indentation. Some of you may like 4 spaces. In order not to argue what is best, please **use tabs for indentation**.

If a code is comited with tab indentation, I can configure my IDE and set 2 space for tabs. If you like 4 spaces, you can checkout the code and set 4 spaces in your IDE. Therefore, using tabs for indentation is very flexible and satisfies all developers.

### Avoid breaking from a scope with `return`

Avoid writing the code as follows:

	db.query(sql, function(err, r) {
		if(err){
			cb(err);
			// DO NOT break ouf of a scope with `return` like this.
			return;
		}
				
		// otherwise do other stuff.
	})

There are `if/else` closes for that. Even though this adds a few more lines, it is safe and does not require to break from a scope. Write as follows:

	db.query(sql, function(err, r) {
		if (err) {
			cb(err);
		}
		else {
			// otherwise do other stuff.
		}
	});

### End every expression with a semicolon

Though, no error occurs, do not forget adding a semicolon at the end of every expression:

	// NOT like this
    db.query(sql, function(err, r) {...})
	
	// But like this
    db.query(sql, function(err, r) {...});

### Always wrap code blocks in curly brackets `{}`

    // DO NOT do this
    if (!result)
       return false;
    
    // Always wrap expressions in curly brackets `{}`
    if (!result) {
    	return false;
    }

### Leave spaces around outer brackets

If there is a set of brackets as in the following example, always leave one space around brackets.

	// NOT like this
	if(err){...}
	
	// But like this
	if (err) {...}

### Leave a space around operators

When writing operators like `!=`, `==`, `>`, `<`, etc., please leave one space before and after them as follows:

    if (apple != banana) {

### Do NOT put a space before `:` when defining Object properties

In the below example, **DO NOT** put a space between `offset` and `:`.

	var obj = {
		offset : parseInt(offset)
	}

Only **one** space **after** a colon `:` should be there like:

	var obj = {
		offset: parseInt(offset)
	}

### Leave a blank line before and after code blocks

In the following case, add a blank line before and after `if` block. This will improve code readability.

	var isAdmin = (arrayUtil.indexOf(r, 'admin') != -1);
 	if (!isAdmin) {
 		...
 	}
 
 Like this:
 
 	var isAdmin = (arrayUtil.indexOf(r, 'admin') != -1);
 	
 	if (!isAdmin) {
 		...
 	}
 
 The exception is when a code block is at the beginning of another code block, i.e. add a line only if the preceding line is one-line expression like in the above case ` 	var isAdmin = (arrayUtil.indexOf(r, 'admin') != -1);`.
 
	if (length > 0) {
		// No need for a blank line here.
     	if (length == 1) {
     		...
     	}
	}
 
## Maintain CHANGELOG

When you commit something, please maintain the change logs in `CHANGELOG.md` file.

The following notations are used in this change log. Listed in the order of importance.

- **NEW** = *New Functionality*
This includes any changes which add new functionality to the application.
- **ENH** = *Enhancements*
The changes which do not introduce any new functionality but improve the functionality of existing features.
- **FIX** = *Bug Fixes*
The changes which fix bugs.
- **REF** = *Code Refactoring*
This includes only those code changes which do not alter the functionality of the application.
- **DOC** = *Updated Documentation*
Changes related to the documentation improvements. This includes the changes to `CHANGELOG.md` as well as `README.md`.
- **COM** = *Improved Comments*
Changes related to updated inline code comments.

Example:

	- NEW: merged latest changes from "master" into "grouping" branch.
	- ENH: added `X` clear button to project search field in "My Groups" page.
	- REF: changed the repository URL to a new Gitlab URL in `package.json`.
	- DOC: updated `CHANGELOG.md`.

## How to release a new version

Besides these, when a new version is released, **no need** to log about it in this `CHANGELOG.md` file because each new feature or bug fix is already logged here. However, when a new version is released, the following actions need to be performed:

1. Bump the version up in the `package.json` file.
2. Update this `CHANGELOG.md` file by replacing the `Unreleased` label with the release date.

        # The following:
        Version 1.1.5 (Unreleased)
        # Should change to:
        Version 1.1.5 (April 5, 2013)

3. When all changes are finished, commit these two files. In the commit message indicate only the biggest change in this release. You can copy the message from the existing change log.

        v1.1.5: added grouping functionality.
