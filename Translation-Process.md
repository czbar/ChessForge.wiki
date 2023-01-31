# Steps in the Process
The translation process involves:
* Manual creation of the `Master.txt` file.
* Generation of `Templates` for the translators.
* Renaming the translations received back from the translators.
* Generating `Resources` files for the program.

![image](https://user-images.githubusercontent.com/7270924/215463291-0506bc41-6264-47bc-94d0-3bdd6493703f.png)

# Create / Update Master.txt

The `Master.txt` text file contains all strings that must be localized (translated). The file is created and maintained manually. 

The lines in the file must either be empty, should start with a comment character or contain 2 text strings separated by the `=` character.

The empty lines and the commented lines are ignored by the tools and are there to help the translators by adding notes and explanations.

Example:

`#Label for automatic (periodic) saving of the Workbook` \
`#! Keep short` \
`AutoSave=Auto Save` 

The first 2 lines are comments for the human translator.

The last line contains a key-value pair. The key on the left-hand side of the `=` character must not contain any spaces. The key must be unique across this file. The value on the right-hand side is what Chess Forge will use in its UI for the default language/culture. 

# Templates

The templates are generated from the `Master.txt` file and are named `Template.ci.txt` where `ci` is the Language/Culture code. The template for the default culture (`en-US`) is called `Template.txt`.

The generated template comments out the key-value pairs from `Master.txt` prefixing them with `english: `. This is to show the translator the English term for the given key. A line is added with the key and no value which is where the translator will insert the string in their language.

`#description: Label for automatic (periodic) saving of the Workbook` \
`#! Keep short` \
`#english: AutoSave=Auto Save` \
`AutoSave=`

If the Translation file (see below) with some or all translations exists already, the template file will be pre-filled using those translations.

# Translation Files

The template files are presented to translators. When the file with translations is returned, it is renamed to `Localized.ci.txt` where, again, `ci` is the Language/Culture code.

The process can be repeated any number of times, as required (e.g., when there are new strings to be translated). In subsequent iterations, the existing translations are not lost because the re-generated templates are pre-filled with the translations from the existing Localized (Translation) files, as explained above. 

# Resource Files

The Translation/Localized files are converted to `Resources.ci.resx` files using the `resgen.exe` utility that comes with Visual Studio.

# Automation

To automate the entire process, download files from the [Translation directory](https://github.com/czbar/ChessForge/tree/master/Translation) and ensure that `CultureInfo.txt` file contains the culture codes that you want to generate resources files for.

Open `Developer PowerShell for VS` and navigate to the downloaded directory. 

Run `GenerateResources.ps1`.

The generated `resx` files will have to be added/updated in ChessForge's Properties folder and added to the project, if not there yet.
