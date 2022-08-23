# What is One Roster?

One Roster is a specification. It's a simple set of tables used to represent educational data. It's a fraction of the size of Aspen's table structure, so trying to squeeze Aspen data into One Roster is sometimes awkward. And you'll probably lose some nuance along the way. But the benefit is: an increasing number of apps "speak" this new language, so this one format can let you interact with dozens of different products/companies. (Without paying to write a custom export.)

One Roster comes in two general flavors:

## What is the "One Roster API"?

This is probably the better (more modern) flavor. With an API: another product can talk directly to Aspen's servers whenever it wants to (or when you tell it to) and pull the data it wants. (It can also pull/query only *targeted* bits of data, which reduces the server's workload.)

If possible: Follett prefers you use the One Roster API. I have never personally used it, though, so that's not what this wiki page is about. You'll have to reach out to your Aspen CRMs for details.

The formal API specifications are here:
http://www.imsglobal.org/oneroster-v11-final-specification

## What is the "One Roster CSV Export"?

You can export One Roster data as a series of CSV tables in a zip archive.

I wrote the first few drafts of this for Follett back around 2016-ish. Last I knew: these were still available on Pando. I think someone even updated them in my absence. (Not a lot, but at least a few changes trickled in.)

The formal CSV specifications are here:
http://www.imsglobal.org/oneroster-v11-final-csv-tables

# What Is The "Birdcage One Roster CSV Export"?

I still do some light maintenance/enhancements to Aspen's One Roster CSV export, even though I don't work for Follett anymore. The current copy of these enhancements is here:

https://github.com/mickleness/aspen-birdcage/blob/master/src/org/abc/tools/exports/OneRosterExport_1_1_Birdcage.java

I am no longer affiliated with Follett/Aspen, though. So I can't update *their* copy on Pando. This open-source space (that you're reading now) is called "Birdcage", so this One Roster CSV Export has "Birdcage" in its name.

# What Are the Enhancements?

The enhancements include:
1. Adding support for non-primary teachers. Previously only the primary teacher for a class was exported, but now we include primary and non-primary teachers.
2. An option to exclude certain schools from the export.
3. The "periods" column in classes.csv is now populated with MST_SCHEDULE_DISPLAY. The One Roster specifications is expecting this to be a simple list of integers, but instead this applies Aspen's schedule-based view: "D(1,4) E(2,3)".
4. Miscellaneous small bug fixes.

# Installing

To set up an Aspen tool that runs the birdcage enhancements I strongly recommend these steps:
1. Install the current One Roster CSV export from pando
2. Make a copy of it
3. In the copy: copy and paste the source code referenced above
4. Save
5. Compile the tool
6. Save again
7. Run