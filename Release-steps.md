This page lists the steps necessary to publish Filebench releases.

1. Tag version should of the form X.Y or X.Y-alphaZ

2. Release title must not contain spaces. Otherwise, sourceforge, that pulls releases automatically from github, creates ugly file names. Specifically, release titles of X.Y or X.Y-alphaZ form seems to be a good convention.

3. Release description must be non-empty. Otherwise sourceforge does not create necessary README.md file in its "Files" section. Description is convenient to organize as a bullet list.

4. After release is done on github it should automatically appear on sourceforge but it might take several minutes.