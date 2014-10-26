1. For fix releases, update the version in the following files:
 - pom.xml
 - com.github.eclipsecolortheme/META-INF/MANIFEST.MF
 - com.github.eclipsecolortheme/pom.xml
 - com.github.eclipsecolortheme.feature/feature.xml
 - com.github.eclipsecolortheme.feature/pom.xml
 - com.github.eclipsecolortheme.test/META-INF/MANIFEST.MF
 - com.github.eclipsecolortheme.test/pom.xml
 - com.github.eclipsecolortheme.updatesite/category.xml
 - com.github.eclipsecolortheme.updatesite/pom.xml

2. Update _CHANGES.md_: Add the current date in parentheses and update the version number if necessary.

3. Commit: `git commit -am "Prepare VERSION release"`

4. Tag: `git tag vVERSION`

5. Build: `mvn clean verify`

6. In [eclipse-color-theme.github.com](https://github.com/eclipse-color-theme/eclipse-color-theme.github.com), do:
 - `git rm update/features/* update/plugins/*`
 - `cp -r ../eclipse-color-theme/com.github.eclipsecolortheme.updatesite/target/repository/* update`
 - `cd update && rm eclipse-color-theme-update-site.zip && zip -r eclipse-color-theme-update-site.zip .. && cd ..`
 - `git add -A . && git commit -m "Update update site"`
 - `git push`

7. Set the version number to the next release version (same files as in step 1).

8. Add an entry for the new version to the top of _CHANGES.md_.

9. Commit: `git commit -am "Increment version"`

10. Push all changes: `git push --tags && git push`

11. Update the Eclipse Marketplace page.

12. Announce the release on Twitter.