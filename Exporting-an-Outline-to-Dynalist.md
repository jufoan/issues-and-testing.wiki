To Export an outline to dynalist:

1. Login to Wordpress, go to the post's outline tab and click the download button to the right of the outline title, which is usually "Talking Points Outline.

2. Rename the downloaded file from *.ftml to *.html.

3 Open the file in Phpstorm. Do a search and replace, all occurrences, on the following strings:
* `"<p>"` to ""
* `"</p>"` to ""
* `"<b>"` to "**"
* `"</b>"` to "**"
* `"<strong>"` to "**"
* `"</strong>"` to "**"
* `"<i>"` to "__"
* `"</i>"` to "__"
* `"<em>"` to "__"
* `"</em>"` to "__"
  

4. Optionally reformat the code (Code->Reformat Code).

5. Save the file, then open the file in Safari.

6. Select all (cmd-a) then copy to clipboard (cmd-c).

7. Go to Dynalist (I used browser interface), create a new document, position the cursor in the first node empty) in the document, then paste (cmd-v). 

If you get a sync error export and import with OPML.

You may need to restructure the outline by outdenting the first level notes and deleting the first node.

Viola!