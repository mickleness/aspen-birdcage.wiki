This page describes two options to export the table of data you're currently browsing in Aspen.

## Context

Both of the exports described below assume you're logged into Aspen and looking at a table of data -- like a list of students. You've tweaked the query and field set just so, and you're thrilled with the exact set of data in front of you. You want to share it with the world (or maybe just the principal/nurse/coach/whatever), but you aren't sure how.

The two new tools below can help. (You'll need to be an admin with access to the "Tools" tab to install them.)

## Export to a File

[Here is an export]( https://github.com/mickleness/aspen-birdcage/raw/master/target/bundles/Export%20to%20File.bundle) that captures whatever table you're currently looking at as a CSV or XLS file.

## Create a New Export

[Here is an export]( https://github.com/mickleness/aspen-birdcage/raw/master/target/bundles/Create%20Export.bundle) that creates a new export for reuse. You'll have to supply the new export ID and name.

This lets you set up an export with no Java or XML expertise.

For example: suppose you're looking a table of students who meet certain criteria. You know Canvas/Blackboard/etc want this list of students, but this list may change on a daily basis. This tool can create an export that always recreates this table of data. Then you can set up a nightly job that runs this new export and SFTP's it to a 3rd party.