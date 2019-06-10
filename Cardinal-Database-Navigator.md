The Cardinal Database Navigator (or "Cardinal") is a webpage that helps you construct model property paths and navigate Aspen database relationships.

# Getting Started

The Cardinal export is an Aspen tool. It includes a little personal info that may be unique to your database, so everyone's output may vary a little. (More on that later.)

To get started:
1. Download this Aspen bundle [here](https://github.com/mickleness/aspen-birdcage/raw/master/target/bundles/Cardinal%20Export.bundle).
2. Log in as an administrator in Aspen.
3. In the "Tools" tab, navigate to the "Exports" side tab.
4. Import the bundle from step 1.
5. Run the tool "Cardinal Export" (ID "ABC-CARDINAL-EXP")
6. (I recommend saving the results page for easy offline access!)

# Tutorial

Every time you select a table a new column is added on the right to further navigate that table. If you eventually select a field/attribute: the rightmost column is a list of column attributes (like the type of that attribute, the number of characters it allows, whether is read-only, etc.).

For example, here is a screenshot showing the model property "relStdPsnOid.psnDob":

![Screenshot Showing relStdPsnOid.psnDob Property](https://github.com/mickleness/aspen-birdcage/raw/master/resources/cardinal-relStdPsnOid-psnDob.png)



When you've navigated to a useful path: the model property and Java bean paths are shown in text fields towards the bottom of the window. Click one of the "Copy" buttons to copy that path. (Then you can paste it into an XML import/export!)

Be sure to experiment with the controls in the bottom of the window to see what works best for you. Do you have a decent grasp of the database table names? Or maybe you kinda know their prefixes? Personally I find the Java names more human-readable ("person" instead of "relPsn"), but that may just be my preference.

By default the export hides disabled columns and empty tables, but those settings are adjustable too.

Note: when you run the export you have the option "Include Table Row Count". This polls each database table (all 500+ of them) to see how many records are in each. This information is useful, because if there are no records in a table we can assume it's generally "unused" and not show it to you. But if you're in a hurry to run the export: you can leave this option unchecked.