1) Find the version number you are going to use for this release The version numbering used the format {major}.{minor}.{maintenance}
The major version number is reserved for massive overhauls in functionality or a change in architecture (for example the move from Windows Forms to WPF was a move from v.1 to v.2). Major version changes usually require a change in the configuration files used in the CodeSource directories.
The minor version number is used for feature changes and bug fixes. The maintenance build number is used for emergency bug fixes. Without any change in functionality.

2) Update release_notes.md with the improvements, bugfixes and breaking changesintroduced by this release. This file will be copied into the release folder when the project is built.

3) Open the properties of the LobsterModel project and change the version number in the Assembly Information to the new number. If applicable, also change the copyright date. The same steps need to also be performed on the LobsterWpf and LobsterLite projects. Make sure that the project changes are saved to file.

4) Switch the build mode to Release and rebuild the entire solution. The build steps should clear out any unnecessary files when the build completes.

5) Switch to the file explorer and make a copy of the LobsterWpf Release folder. Change the name of that folder to "Lobster" and compress that directory into a zip file called lobster_x_y_z.zip where x,y and z are the version numbers. It is important that the release folder is called Lobster and then compressed as a zip file to ensure that the auto-updater can navigate the release correctly. Any change to the build process will require an update to the auto-updater as well.

6) Commit the changes to Git as "Release {version number}" and push up to GitHub. You can make a tag now or let GitHub create on for you.

7) Go to the releases page in GitHub ([https://github.com/marshl/Lobster/releases](https://github.com/marshl/Lobster/releases)) and create a new Release. Set the tag for the release (v.x.y.z) and set a good name (preferably including the version number). Set a description for the release that includes what changes were made in this release. Upload the zip file as an attachment and submit the release. Any users of Lobster should now be prompted to auto-update Lobster the next time they start the program. However, if any issues occur it may be best for the uses to download the release manually.