This page describes how to configure an XML-based import to use [Cub-style output](https://github.com/mickleness/aspen-birdcage/wiki/Cub-Tools).

# Verification

This assumes you already have an XML-based import.

If you're not sure if your import is XML-based, follow these steps:
1. Log into Aspen as an administrator
2. Click the "Tools" tab
3. Click the "Imports" side tab
4. Navigate to the import you're interested in.
5. Click the pencil icon next to "XML definition". A new window should open that contains several lines of XML.
6. Click the pencil icon next to "Source code". A new window should open that is mostly empty.

# Installing the Customizations Jar

You only need to install the customizations jar once, but you may need to review this step to copy the ID of the jar.

1. Download the [customizations jar](https://github.com/mickleness/aspen-birdcage/raw/master/lib/customizations.jar).
2. Log into Aspen as an administrator
3. Click the "Tools" tab
4. Click the "Procedures" side tab.
5. Under "Options" select "Upload Jar..."
6. Click "Browse" and select the jar file you downloaded in step 1. (In the file dialog: click "Open" to finish selecting the file.)
7. In the Jar popup window: scroll down the table to find the last row that starts with "Cust". Copy and paste that ID. It should resemble "Cust191013", although the exact numbers may vary.

(These numbers are the date the jar was last updated. "Cust191013" means "2019, October 13".)

If you received an error uploading your jar: you may need to reach out to me (Jeremy Wood) or Aspen's Customizations team.

# Configuring XML Import

Even if you already installed the customizations jar: review the previous section and be sure to copy the "Cust" ID to the clipboard. (You should copy something like "Cust191013".)

1. Click the "Tools" tab
2. Click the "Imports" side tab
3. Navigate to the import you're interested in.
4. Set the "Jar Plugin ID" field to "Cust191013:com.follett.cust.cub.XmlDefinitionImportCub", but replace "Cust191013" with whatever your exact jar ID is.

... if you don't see a "Jar Plugin ID" field:

5. Click the "Imports" side tab (to return to list view)
6. Click the "Field set menu" button, then "Manage Field Sets"
7. Either edit or copy an existing field set
8. Click "Edit"
9. Make sure "Jar Plugin ID" and "Jar Plugin Field" are included in the field set
10. Save the field set changes as you close windows.
11. Navigate to the import you're interested in.
12. In the upper-right: change the field set to the field set you just updated

Now you should see a "Jar Plugin ID" field (so you can complete step 4).

# Input Parameters

This part is optional. Now that this is a Cub import, you can (if you want to) add these input parameters:

```
<tool-input allow-school-select="false" district-support="false">
  <input name="saveBehavior" data-type="string" display-type="select" display-name="Save Behavior" default-value="saveZeroErrors" required="true">
    <option value="saveNever" display-name="Don't Save Any Changes" />
    <option value="saveAlways" display-name="Save All Possible Changes" />
    <option value="saveZeroErrors" display-name="Only Save If Error-Free" />
  </input>
  <input name="emailRecipients" data-type="string" display-type="text" display-name="Email to" required="false" default-value="" />
  <input name="showSummary" data-type="boolean" display-type="checkbox" display-name="Show Summary View" default-value="true" />
</tool-input>
```