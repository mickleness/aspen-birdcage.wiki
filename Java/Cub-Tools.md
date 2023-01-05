This page describes a set of Aspen tools known as the "Cub Architecture" that offer enhanced output, monitoring, and a few other misc features.

# Introduction

Aspen's basic tools (imports, exports, reports and procedures) haven't changed much over the years. The cub tools are an attempt to modernize these tools with some new ideas. The primary goal is to offer useful feedback/features for Aspen users, and a secondary goal is to make adopting these changes as easy as possible for developers.

These tools are available in the [customizations jar](https://github.com/mickleness/aspen-birdcage/blob/master/lib/customizations.jar). These were written by Follett's customization's team and can be integrated into most Aspen tools.

# Features / Enhancements

Below is a list of the features / enhancements the cub tools offer.

## Preview Mode

Cub imports and procedures can run in "preview mode". This lets you test drive tools before actually committing them to the database.

The original motivation for this feature is to screen for errors. For example you can repeatedly run an import in preview-only mode and examine any possible errors in the source file with each iteration.

The following input XML lets the user choose how to save their changes:
```
<input name="saveBehavior" data-type="string" display-type="select" display-name="Save Behavior" default-value="saveZeroErrors" required="true">
     <option value="saveNever" display-name="Don't Save Any Changes" />
     <option value="saveAlways" display-name="Save All Possible Changes" />
     <option value="saveZeroErrors" display-name="Only Save If Error-Free" />
</input>
```

## Rich HTML Output

Cub imports and procedures produce rich HTML output instead of a plain text output.

This is not just a cosmetic enhancement; the output details exactly what changes (if any) were made. For example here is sample output from a procedure:

<a href="https://github.com/mickleness/aspen-birdcage/raw/master/resources/cub-sample-procedure-html.png"><img width="720" height="350" src="https://github.com/mickleness/aspen-birdcage/raw/master/resources/cub-sample-procedure-html.png"></a>

Cub imports also enumerate exactly which rows of input data produced errors.

(All tables in the output have a built-in limit, so only the first few hundred rows are featured.)

## XLSX Support

Aspen imports have always supported .xls Excel files. Cub imports support .xlsx Excel files. ([What's the difference?](http://www.differencebetween.net/technology/difference-between-xls-and-xlsx/))

Also cub imports have an improved file-parsing model. Using traditional Aspen imports: you have to decide if you want your parent class to be "TextImportJavaSource" (for CSV data) or "XlsImportJavaSource" (for XLS data). All cub imports support CSV, XLS, and XLSX interchangeably. (And if you have another file format you'd like to support: it's relatively simple to add a new parser, too.)

## Performance Profiler

If your tool is taking too long to execute: turn on the performance profiler to see where your time is going. Sometimes this will expose potential improvements to developers.

These input parameters let you control what is logged and in what detail:

```
<input name="monitorIncludeSummaryLog" data-type="boolean" display-type="checkbox" display-name="Include Summary Monitor Log" default-value="true" />
<input name="monitorIncludePerformanceTimer" data-type="boolean" display-type="checkbox" display-name="Include Performance Monitor Log" default-value="false" />
<!-- 2097152 is 2 MB of text -->
<input name="monitorDetailCapacity" data-type="string"  display-type="text" display-name="Max Monitor Log Size" required="false" default-value="2097152" />
<!-- You can use any subset of: "connection,save,delete,transaction,operation,result,iterator" -->
<input name="monitorDetailLogList" data-type="string"  display-type="text" display-name="Log List" required="false" default-value="connection,save,delete,transaction,operation,result,iterator,retrieve" />
<input name="monitorAutosaveInterval" data-type="string"  display-type="text" display-name="Log Autosave Interval" required="false" default-value="60000" />
```

## Export File Type

Cub exports support multiple file formats. Just add this input parameter and let the user decide how they want to view their data:

```
<input name="exportFileType" data-type="string" display-type="select" display-name="File Type" default-value="csv" required="true">
 	<option value="csv" display-name="CSV" />
 	<option value="html" display-name="HTML" />
 	<option value="json" display-name="JSON" />
 	<option value="xls" display-name="XLS" />
 	<option value="zip" display-name="ZIP" />
</input>
```

# Developer Notes

This section contains technical notes for java developers about implementation / integration.

## Logging / Listeners

All cub tools use a new X2Broker extension: the BrokerCub. This adds a suite of listeners to most methods so we can log queries and CRUD events. As long as you stick to the default broker returned by `myTool.getBroker()` this will automatically log everything.

(Of course you can use the BrokerCub and its listeners without actually using the official set of "cub tools" if you really want to.)

Tools cannot be fully migrated if they instantiate their own X2Brokers outside of the `getBroker()` method. You can still pick up some benefits (like HTML output), but you cannot automatically listen to database transaction. (At least not yet. Ask the customization team for this enhancement if needed!)

The one notable exception regarding logging is `retrieveReference`. For example: if a query returns a SisStudent and you call `myStudent.getPerson()` then that implicitly uses a different broker (that we can't monitor) to get the SisPerson bean.

## Checking Customizations Jar Versions / Availability

Cub tools require the Customizations jar. Do you already have a version installed? Here's how to find out:

1. In Aspen under the "Tools" tab: select "Procedures".
2. Under the "Options" menu: select "Upload Jar..."

You should see a table of jar ID's. Four or five years ago the Customizations jar had an ID resembling "Cust180508" (where the numbers indicated the date (YYMMDD) that jar was released). I think (?) in more recent years there are new naming conventions, so you might (?) see new IDs like "customization".

There may also be ID's related to SIF jars. Or there may be an empty table with no jars at all.

If you have a Customizations jar ID: make a note of what it is, and proceed to the "Integrate" section.

## Installing the Customizations Jar

If you don't already have the customizations jar, you need to install it. Here's how:

1. Download the customizations jar. [Here](https://github.com/mickleness/aspen-birdcage/blob/master/lib/customizations.jar) is a copy, but there might be a more up-to-date copy with Pando's portable reports.
2. In Aspen under the "Tools" tab: select "Procedures".
3. Under the "Options" menu: select "Upload Jar..."
4. Upload the jar from step 1.
5. Look at the available jar IDs. One or more should start with "Cust". Select and copy the highest number you see. (For example "Cust180508" indicates that jar was built in 2018 on May 8th.) Remember this ID for the "Integrate" section.

## Integrate the Customizations Jar With Your Aspen Tool

By now you should know the Customization Jar ID. (If you don't: revisit the last two sections.)

Here's how to integrate it with you Aspen import/export/procedure:

1. Navigate to your tool
2. Turn on the "Jar Plugin" field if it's not already in your field set.
3. Paste the jar ID from your clipboard into the "Jar Plugin" field.

## Migration

### For Java-based Tools:

To migrate a Java-based tool to the cub architecture, you should start with these steps:

1. Add "Cub to the end of the class name you're extending. Here is the current list of supported cub tools:

| Original Class                                                | Cub Subclass                                     |
| ------------------------------------------------------------- | ------------------------------------------------ |
| com.follett.fsc.core.k12.tools.exports.ExportJavaSource       | com.follett.cust.cub.ExportJavaSourceCub         |
| com.x2dev.sis.tools.reports.GradeReportJavaSource             | com.follett.cust.cub.GradeReportJavaSourceCub    |
| com.follett.fsc.core.k12.tools.imports.ImportJavaSource       | com.follett.cust.cub.ImportJavaSourceCub         |
| com.follett.fsc.core.k12.tools.procedures.ProcedureJavaSource | com.follett.cust.cub.ProcedureJavaSourceCub      |
| com.follett.fsc.core.k12.tools.ReportDataGridJavaSource       | com.follett.cust.cub.ReportDataGridJavaSourceCub |
| com.follett.fsc.core.k12.tools.reports.ReportJavaSourceNet    | com.follett.cust.cub.ReportJavaSourceNetCub      |
| com.follett.fsc.core.k12.tools.imports.TextImportJavaSource   | com.follett.cust.cub.TextImportJavaSourceCub     |
| com.follett.fsc.core.k12.tools.ToolJavaSource                 | com.follett.cust.cub.ToolJavaSourceCub           |
| com.follett.fsc.core.k12.tools.imports.XlsImportJavaSource    | com.follett.cust.cub.XlsImportJavaSourceCub      |
| com.follett.fsc.core.k12.tools.exports.XmlDefinitionExport    | com.follett.cust.cub.XmlDefinitionExportCub      |
| com.follett.fsc.core.k12.tools.imports.XmlDefinitionImport    | com.follett.cust.cub.XmlDefinitionImportCub      |

2. In every non-private method: try calling `super.methodName()` first. For example: if you've overwritten `initialize` or or `saveState`: call `super.initialize()` or `super.saveState(userData)` first. The cub classes probably use those methods.
3. Remove transactions. The "preview-only" feature relies on running the tool in a single transaction that can be rolled back if there is an error or if the user indicated they never wanted to save changes.
4. Fix potential errors and/or test. The method signatures were intended to be as low-maintenance as possible to help migrate to the cub architecture.

### For XML-based Imports

If you have an XML-based import that doesn't use any Java source code, follow these steps after installing the Customizations jar:

1. Add this Java source code to your XML import:

```
import com.follett.cust.cub.XmlDefinitionImportCub;

public class MyImport extends XmlDefinitionImportCub {
  // intentionally empty
}
```

(An import can have XML *and* Java defined at the same time. By default all XML imports execute `com.follett.fsc.core.k12.tools.imports.XmlDefinitionImport`, but you can override that.)

2. Compile the import. (If this step fails: it probably means the Customizations jar isn't installed correctly.)
3. (Optional) In the input parameter XML, you can now copy and paste the `saveBehavior` parameter defined above.
4. Save the import

### For XML-based Exports

If you have an XML-based export that doesn't use any Java source code, follow these steps after installing the Customizations jar:

1. Add this Java source code to your XML export:

```
import com.follett.cust.cub.XmlDefinitionImportCub;

public class MyExport extends XmlDefinitionImportCub {
  // intentionally empty
}
```

2. Compile the export.
3. (Optional) In the input parameter XML, you can now copy and paste the `exportFileType` parameter defined above.
4. Save the export.