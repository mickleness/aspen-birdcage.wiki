This page describes Aspen jars, how they relate to Aspen tools, and the customizations jar.

# What are Aspen Jars?

In short: Aspen jars are a way for Aspen developers to add plug-ins for Aspen tools. (And by "tools": I mean imports/exports/procedures/reports.)

Here are steps to view/manage your jars in Aspen:

1. In Aspen under the "Tools" tab: select "Procedures".
2. Under the "Options" menu: select "Upload Jar..."

You should see something like this:

![image](https://user-images.githubusercontent.com/7669569/211905932-1329760a-aaf3-4abb-8b80-d323d4ccc244.png)

# Where Can I Find the Customizations Jar?

If your "Plugin information" table shows any IDs that start with "Cust": those are customization jars. You already have one (or more) installed.

If you don't have one: you can download [this copy](https://github.com/mickleness/aspen-birdcage/blob/master/lib/customizations.jar) from 2022. Really the customizations team is the best source to get the most current customizations jar -- but this wiki isn't run by them.

You can also go through Pando's [Aspen's Portable Solutions](https://pando.myfollett.com/pando/catalog/index.html) and download some of the large zipped tools. Peak inside the zip file: they probably have a .jar file in there.

Once you have a jar file on your machine: follow the steps in the first step and click the "Import" button to add that jar.

# How Aspen Tools Reference Jars

Every Aspen tool has two fields that can reference jars. These fields are hidden by default, so if you want to view/edit them you have to modify the current field set to include "Jar ID" and "Jar Plugin Path".

Here are steps to add these fields to your imports. (You may need to repeat these steps for each tool type: imports/exports/etc.)

1. Click the "Imports" side tab (so you're in list view)
2. Click the "Field set menu" button, then "Manage Field Sets"
3. Either edit or copy an existing field set
4. Click "Edit"
5. Make sure "Jar Plugin ID" and "Jar Plugin Field" are included in the field set
6. Save the field set changes as you close windows.
7. Navigate to the import you're interested in.
8. In the upper-right: change the field set to the field set you just updated

I don't know exactly why there are *two* fields instead of one, but here's what (I think) I know about these two fields:

## The "Jar Plugin ID" Field

This field can refer to a to a jar ID *and* a specific piece of code inside that jar.

For example:

Suppose you have an XML-based import, and it has no Java source code attached. You can paste `Cust191013:com.follett.cust.cub.XmlDefinitionImportCub` into the "Jar Plugin ID" field, and that tells the export to run the `XmlDefinitionImportCub` Java class from the jar with the ID "Cust191013".

## The "Jar Plugin Path" Field

This field can refer to a jar ID that your tool's Java source code needs to compile.

For example:

Support your tool's Java source code extends `com.follett.cust.cub.XmlDefinitionImportCub`. In order to compile without errors, the "Jar Plugin Path" field needs to be set to a jar ID such as `Cust191013`.

If you try to compile a tool and it says something like `package com.follett.cust.cub does not exist` or `cannot find symbol`: that may mean the Java source code is trying to refer to a jar, but the "Jar Plugin Path" field is empty/incorrect.

# Technical Details

(The rest of this page is just wonky technical stuff, but if you're really interested feel free to keep reading...)

## More About Aspen's Jar Support

A [jar file](https://en.wikipedia.org/wiki/JAR_(file_format)) is a basically a zip archive of Java resources. (And it can also include other non-Java files, too.)

Jar files can also be digitally signed as a security precaution. All Aspen jars have to be signed by Follett for Aspen to accept it, so it isn't possible for 3rd party developers to write their own Aspen jars.

(I did develop the [Breakout](https://github.com/mickleness/aspen-birdcage/blob/master/src/org/abc/tools/breakout/Breakout.java) class as a hacky substitute for jars, though. This lets me write reusable code that multiple tools can reference. It gets crammed into one unwieldy file in the final export.)

As of this writing I think there are only two Aspen teams that develop their own jars: the SIF team and the customization team.

## Why Are There So Many Jars?

The short answer: for your protection.

The long answer:

If the customization team writes an export for you in 2020: they may attach a specific jar to that export. (Maybe "Cust1.0"). Then if they write an unrelated export in 2023: they'll attach a separate jar (maybe "Cust2.0").

This way each tool only ever references the jar it was originally shipped with. The new jar may be filled with awesome new features and bug fixes, but it may also introduce side effects. The last thing you want is for a nightly export that has been running every week since 2020 to break overnight because someone touched some completely unrelated import, right?

Now if you know the latest jar includes some important fixes that your 2020 tool may benefit from: you can try to upgrade the jar it references. If you're feeling bold you can switch the jar ID yourself, or if you're feeling rich you can petition the customizations team to do it for you. But that needs to be a deliberate step where someone (either you or Follett) is responsible for testing it to make sure it doesn't introduce any unintended side effects.

## What's Unique About an "Aspen Jar"?

To my knowledge there are only two things that are unique about an Aspen jar (vs a generic jar file):
1. The "jar ID" that Aspen relies on is embedded in the MANIFEST.MF file.
2. The contents are signed with a unique Follett certificate.

And every few years: code certificates expire. That means every few years a jar that *used* to upload fine will fail as a security precaution. When this happens you need to ping Aspen's customization team for an up-to-date (newly resigned) jar.

