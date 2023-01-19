This page describes Aspen jars, how they relate to Aspen tools, and the customizations jar.

# What are Aspen Jars?

In short: these files are a way for internal Aspen developers to add plug-ins for Aspen tools. (And by "Aspen tools": I mean imports/exports/procedures/reports.)

Here are steps to view/manage your jars in Aspen:

1. In Aspen under the "Tools" tab: select "Procedures".
2. Under the "Options" menu: select "Upload Jar..."

You should see something like this:

![image](https://user-images.githubusercontent.com/7669569/211905932-1329760a-aaf3-4abb-8b80-d323d4ccc244.png)

## Technical Details

(Feel free to skip this section.)

### More About Aspen's Jar Support

A [jar file](https://en.wikipedia.org/wiki/JAR_(file_format)) is a basically a zip archive of Java resources. (And it can also include other non-Java files, too.)

Jar files can also be digitally signed as a security precaution. All Aspen jars have to be signed by Follett for Aspen to accept it, so it isn't possible for 3rd party developers to write their own Aspen jars.

(I did develop the [Breakout](https://github.com/mickleness/aspen-birdcage/blob/master/src/org/abc/tools/breakout/Breakout.java) class as a hacky substitute for jars, though. This lets me write reusable code that multiple tools can reference. It gets crammed into one unwieldy file in the final export.)

As of this writing I think there are only two Aspen teams that develop their own jars: the SIF team and the customization team.

I'm guessing some of the incentive for adding jar support includes:
* It encourages [code reuse](https://en.wikipedia.org/wiki/Code_reuse), which is a pillar of modern programming. For example: if you write code that allows XLSX export you don't want to copy and paste that into 20 different exports. You want it in one place (now the jar), and 20 different tools can reference it.
* It allows teams to release updates on their own schedule. The "core team" plans Aspen releases several months in advance, and its understandably hard to get them to adjust their release schedule. But if a crisis comes up: the customizations team shouldn't want to wait months until Aspen X.Y gets released. They should be able to push an update to their code tomorrow.

### Why Are There So Many Jars?

The short answer: for your protection.

The long answer:

If the customization team writes an export for you in 2020: they may attach a specific jar to that export. (Maybe "Cust1.0"). Then if they write an unrelated export in 2023: they'll attach a separate jar (maybe "Cust2.0").

This way each tool only ever references the jar it was originally shipped with. The new jar may be filled with awesome new features and bug fixes, but it may also introduce side effects. The last thing you want is for a nightly export that has been running every week since 2020 to break overnight because someone touched some completely unrelated import, right?

Now if you know the latest jar includes some important fixes that your 2020 tool may benefit from: you can try to upgrade the jar it references. If you're feeling bold you can switch the jar ID yourself, or if you're feeling rich you can petition the customizations team to do it for you. But that needs to a deliberate step where someone (either you or Follett) is responsible for testing it to make sure it doesn't introduce any unintended side effects.

# How Aspen Tools Reference Jars

Every Aspen tool has two fields that can reference jars. These fields are hidden by default, so if you want to view/edit them you have to modify the current field set to include "Jar ID" and "Jar Plugin Path".

If a tool references a jar: then when you export it as a zipped tool bundle the jar is automatically stored in the zip archive. So whether you import a tool from Pando or from a colleague on a mailing list: a tool bundle can sometimes include a jar. (That's usually why *some* tools are well over 1 MB, and some tools are under 10 KB.)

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

# Where Can I Find the Customizations Jar?

The best answer is "from the customizations team".

But this wiki is not run by them, so... all I can offer instead are copies like [this one](https://github.com/mickleness/aspen-birdcage/blob/master/lib/customizations.jar) from 2022.

You can also go through Pando's [Aspen's Portable Solutions](https://pando.myfollett.com/pando/catalog/index.html) and download some of the large zipped tools. Peak inside the zip file: they probably have a .jar file in there.

Once you have a jar file: follow the [steps here](https://github.com/mickleness/aspen-birdcage/wiki/The-Customizations-Jar/_edit#what-are-aspen-jars) to access the "Import" button to add your jar.


