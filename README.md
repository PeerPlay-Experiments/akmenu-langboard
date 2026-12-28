# AKMenu-Next Language Board
Community-made language options for AKMenu-Next. This repository is not affiliated with AKMenu-Next or it’s developers.
## Contributing
You can contribute to this repository by the following:
### Adding Language Packs
To submit a language pack for review, attach the language.txt file to a new issue and submit it. If it passes review, the pack will be added and a new entry will be created for it.
### Reviewing Language Packs
When reviewing language packs, the following criteria must be met for the pack:
- All necessary fields are included and completed
- The pack works on a recent version of AKMenu-Next
- The pack doesn’t already exist (must be at least 30% different from another pack and not use the same name)
- The pack doesn’t break any of the existing parts of AKMenu-Next

If a pack doesn’t follow these rules, it will not be accepted.
### Creating Entries
After a pack has been reviewed and accepted, an entry will be created. To create an entry, one must:
- Upload the language pack into the main branch at /packs/language-name.txt (use the name of the language in the issue [e.g. LOLcat.txt], not the file’s name, language.txt, or language-name.txt)
- Create an entry in entries.json. Follow the template at the top of the file, and fill in all fields with that of the issue. Set the time and date of publishing to that in UTC.

The update script should pick up on this once the change has been committed.
### Improving upon the underlying source code
If you encounter any bugs, please report them and/or fix them to make the experience better for all users of the site. Please not use AI in any way during the bug fix process.
