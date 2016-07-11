This page lists the steps necessary to publish Filebench releases.

1. Tag version should be of the form *X.Y* or *X.Y-alphaZ*

2. Release title must not contain spaces. Otherwise, sourceforge (which pulls releases automatically from github) creates ugly file names with spaces. Specifically, release titles of *filebench-X.Y* or "filebench-X.Y-alphaZ* form seems to be a good convention.

3. Release description must be *non-empty*. Otherwise sourceforge does not create necessary README.md files in its "Files" section. Description is convenient to organize as a bullet list.

4. After a release is done on github it should automatically appear on sourceforge. But it is necessary to verify this. Notice, that it might take several minutes for sourceforge to pull the new release.