# Steps in the Process
The translation process involves:
* Manual creation of the `Master.txt` file.
* Generation of `Templates` for the translators.
* Renaming the translations received back from the translators.
* Generating `Resources` files for the program.

# Create / Update Master.txt

The `Master.txt` text file contains all strings that must be localized (translated). The file is created and maintained manually. 

The lines in the file must either be empty, should start with a comment character or contain 2 text strings separated by the `=` character.

The empty lines and the commented lines are ignored by the tools and are there to help the translators by adding notes and explanations.

Example:

`#Label for automatic (periodic) saving of the Workbook` \
`#! Keep short` \
`AutoSave=Auto Save` 

The first 2 lines are comments for the human translator.

The last line contains a key-value pair. The key on the left-hand side of the `=` character must not contain any spaces. Th ekey must be unique across this file. 

Use MasterTranslator tool to generate template files from Master.txt. 

![image](https://user-images.githubusercontent.com/7270924/215463291-0506bc41-6264-47bc-94d0-3bdd6493703f.png)

If there is already is a Translation file for a given locale, all translations from the file will be added to the Template.

The Template is presented to the Translator who will fill out the Template and return the translated and renamed file for use in production. 

The process can be iterated any number of times as needed (e.g., when there are new strings to be translated).  