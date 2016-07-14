This page lists the steps necessary to publish Filebench releases.

1. Tag version should be of the form **X.Y.Z** or **X.Y-alphaZ**

2. Release title must not contain spaces. Otherwise, Sourceforge (which pulls releases automatically from github) creates ugly file names with spaces. Specifically, release titles of **filebench-X.Y.Z** or **filebench-X.Y-alphaZ** form seems to be a good convention.

3. Release description must be *non-empty*. Otherwise Sourceforge does not create necessary README.md files in its "Files" section. Description is convenient to organize as a bullet list. *Notice:* sometimes, even though release description is in place, README.md is not exported to Sourceforge. We ignore this small glitch.

4. After a release is done on Github it will automatically appear on Sourceforge. Note: it might take several minutes for Sourceforge to pull the new release.