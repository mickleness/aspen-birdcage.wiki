One of the limitations of writing Aspen tools is: you can't reuse code easily. (You don't want to reinvent wheel.java every time you need a wheel, do you?)

Aspen developers can get around this by using a jar, but non-Aspen folks don't have that option. Aspen's state reporting and customizations team maintain their own jars so they can write complex code and swap it into Aspen without waiting for a major release. But for security reasons: a jar has to be digitally signed by Follett, so 3rd party developers don't have this option.

But the birdcage project has its own special trick to help reuse code: the BundleWriter and the Tool annotation.

For example: open up the QuickLetterEmailData export. It relies to the QuickLetterEmailHelper class. If you just copy and paste the source code to QuickLetterEmailData into Aspen: you can't compile that code as-is, because the QuickLetterEmailHelper is missing.

But if you look in the [target/bundles](https://github.com/mickleness/aspen-birdcage/tree/master/target/bundles) directory: that bundle is compiler-error free. These bundles are written by the BundleWriter class, which looks over your source code and identifies any extra code your tool depends on. That code is inserted into the java source code that goes into the bundle.

## The Tool Annotation ##

The BundleWriter relies on the Tool annotation. For example, the QuickLetterEmailData declaration is preceded by this line:

`@Tool(id = "ABC-QL-EMAIL", name = "Quick Letter - Email", input = "QuickLetterEmailInput.xml", category = "Quick Letter", nodes = "key=\"student.std.list\" build-view=\"true\" org1-view=\"true\" health-view=\"true\" iep-view=\"true\" school-view=\"true\" staff-view=\"true\"")`

The XrayExport has a simpler annotation:

`@Tool(id = "ABC-XR-EXP", name = "X-ray Jar Export", type = "export")`

These annotations tell the BundleWriter how to setup the zip file it exports.

The BundleWriter can only prepare Aspen tool bundles for classes that have this annotation.

## Versioning ##

Being able to reuse code is great, but it comes with some complications that we need to understand.

When a bundle is created: you're basically getting a snapshot of all the related classes at that moment in time. So if you make bundle X on August 1st, the code is frozen to reflect how it looked on August 1st.

Now suppose on October 1st we create a new tool: bundle Y. It reuses some of the same code X uses, and it makes some changes. You upload Y to your Aspen server, but you don't re-upload X.

The good news is: if the changes you added introduce bugs, then X remains bug-free. It remains frozen in time, just like it was on August 1st.

The bad news is: if the changes you added fixed bugs: then X remains buggy. Because it's still stuck in it's August 1st state. In this case: you'd need to re-upload X to pick up the new changes.

This is NOT how the "external sources" feature works. In Aspen if you've configured X and Y to point to an external source Q, and then you update Q: then X and Y automagically pick up those changes.
