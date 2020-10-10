In this wiki page, we will take a detailed look at some of the extension features including some of the features we introduced in the `004 Basic Controls` wiki page.


***

### `Continuous Browsing Mode`: 

Once a page has been transformed by the extension, clicking on any link in the transformed view will render the contents of the linked page in the transformed view.  That is, you don't need to run the extension again after loading that link.  To return to the original view of any newly loaded/transformed page, simply click on the browser action button to revert to the original view.

***

### `Right Click & Tranquilize!`: 

Sometimes, when reading a page (regular view or transformed by the extension) you may want to open a link in the transformed view, but in a different tab since you have not completed reading the current page/article.  To do this, simply right click on the link and select `Tranquilize!` from the context menu.  The following screenshot shows how the context menu item looks.  Note that the `Tranquilize!` item may appear in a different location on your right click context menu depending on other customizations made to your browser.  This feature is not supported on Android:

[[screenshots/007_right_click_tranquilize.png]]


***

### `Transform only selected text`: 

Sometimes, you may want to transform just a small portion of the page into a readable view.  To do this, select the block of text to transform, right click, and select `Tranquility Reader -> Tranquilize Selection!` from the context menu.  The following screenshot shows how the context menu item looks:

[[screenshots/008_tranquilize_selection_menu.png]]

On clicking the `Tranquilize Selection!` menu option, the transformed page will only contain the selected text.  For example:

[[screenshots/009_tranquilize_selection_after.png]]


***

### `Add Note/Annotation`: 

You can add a note/annotation to you transformed page.  Adding a note will automatically save the transformed page to you browser profile and it can be retrieved later (across browser sessions).  Typically you add a note in the transformed view.  So, first transform a page using the extension; then select a portion of text, right click, and select `Tranquility Reader -> Add Note!` from the context menu.  The following screenshot shows how the context menu item looks:

[[screenshots/010_tranquility_add_note_menu.png]]

On clicking the `Add Note!` context menu option, you will get a pop-up form into which you can add your note/annotation and when you are done with you note, click on the `Submit` button (or `Cancel` if you do not want to add the note/annotation).  The following screenshot show how the pop-up form looks:

[[screenshots/011_tranquility_add_note_form.png]]

Once a note is added, the selected text to which we attached a note/annotation is highlighted using the `Annotation Highlight Color` code specified in the extension options/preferences.  The following screenshot shows how such highlighted text looks like:

[[screenshots/012_tranquility_annotation_highlighted.png]]

To access your note/annotation, you simply need to click on the highlighted text.  A pop-up form will show your note.  Click anywhere on the empty body of the transformed page to close the pop-up.  The following screenshot shows how your note will look like in the popup:

[[screenshots/013_tranquility_click_note_to_display.png]]

To edit/modify your note annotation, simply click within the pop-up with you note/annotation and start editing!  Click anywhere on the empty body of the transformed page outside the note to save you changes and close the pop-up.  To delete a note, you can edit it and remove all of the text in the pop-up.  At this time, the selection to which you added the note is still highlighted.  So, to delete a note, you may want to edit it and replace the original note with something like "<deleted node>" to indicate that this note is deleted.


You can add multiple notes to your transformed page.  A sample screenshot shows an example with two notes:

[[screenshots/014_tranquility_multiple_notes.png]]

To view all of your notes together, click on the (+) button/control at the right bottom of the transformed page and select `View Notes`.  The following screenshot from the `004 Basic Controls` wiki page show the `View Notes` button:

[[screenshots/005_tranquility_basic_controls_2.png]]

When you click on the `View Notes` button, all of your notes are collated and shown with the contextual highlighted text to which you added the note annotation.  Click anywhere on the empty body of the transformed page to close the notes view.  The following screenshot how such a popup looks:

[[screenshots/015_tranquility_notes_view.png]]

Please keep in mind that these notes/annotations are not available when you save the transformed page to a PDF file.


***

### `More Links`: 

After clicking on the (+) control at the bottom right corner of the transformed page, click on the `More Links` button and you will see a pop-up with additional links (related articles etc.) that were available on the original website (but which are not a part of the main article).  Click on any link and the extension will load the link and automatically transform it into a readable view.  If you want to revert to the current transformed page, simply click anywhere on the empty body of the page to dismiss the pop-up.

For example, with our sample page shown in earlier wiki pages, you will see:

[[screenshots/016_tranquility_more_links.png]]


***

### `Read Later` & `Offline Links`:

To save a page to your browser profile for retrieving and reading at a later time, click on the (+) control at the bottom right corner of the transformed page and click on the `Read Later` button.  The transformed page is saved.  To access the saved page, click on the (+) control, and then click on `Offline Links` and you will see a pop-up with the pages saved for reading later; for example:

[[screenshots/017_tranquility_offline_links.png]]

Note that there are two saved pages in the above screenshot.  The first page was saved when we added an annotation/note in the example earlier in the wiki.  Whenever you add a note, the transformed page is automatically saved for reading later.  The second link was created by explicitly clicking on the `Read Later` button.  To access a saved page, simply click on the corresponding link. To delete a saved page, simply click on the red color `x` icon before the link.  To revert to the transformed page, simply click anywhere on the empty body to dismiss the pop-up with the saved pages.  These saved pages are available across browser restarts.

Note that this workflow is available to access offline pages only when you have transformed a page through the extension.  If you want to access your offline pages without having run the extension on any webpage, the steps are outlined in `Exporting & Importing Offline Links` below.

***

### `Exporting & Importing Offline Links`:

Navigate to the options/settings/preferences page for the extension:

[[screenshots/018_tranquility_view_export_import.png]]

Under `View/Export/Import Offline Pages`, click on the `Export` button to save the offline pages to a json file.  The default file name format is "tranquility_export_data_<YYYYMMDD>_<HHMISS>.json".  Save it to a folder of your choice.

To import a saved json file into a new instance of the browser (or a different computer), click on the `Import` button and select the appropriate json file saved by following the export steps above.

To view the offline pages, click on the `View` button.  The offline links will open in a new tab:

[[screenshots/019_tranquility_view_pages_offline.png]]
