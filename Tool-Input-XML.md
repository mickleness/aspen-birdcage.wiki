This page discusses Aspen's tool-input XML.

Note this is not meant to be a complete guide, and the information presented here is not vetted by or approved by Follett. This is meant to a community-driven wiki page.

# Context

Any tool in Aspen (which can be a report, procedure, import, or export) includes an optional XML file that sets up the input parameters for that tool. This can include checkboxes, pulldowns, dates, picklists, text fields, labels, tabs, and groups.

# XML Definitions

This section describes known XML tags and attributes. This is not a complete list, and readers are welcome to add (or request) more info.

## tool-input

The **tool-input** tag is the root tag of an input XML file. It can include the following child tags: `input`, `text`, `group`, `tab`.

### Attributes

1. **refresh** This optional attribute indicates the parent window should refresh when this tool completes. You should generally use this attribute as `refresh="0"`. The number here refers to the action ID that the parent window receives. A zero is a generic refresh. Occasionally Aspen developers may use a more specific ID, but that's because they have insider knowledge about which events the parent page supports.
2. **context** This optional attribute identifies the type of record a procedure is typically run from. This must be a fully qualified classname, such as `context="com.x2dev.sis.model.beans.SisStudent"`. (What if you don't know what the classname of a record is? That's beyond the scope of this page, but the [Aspen-XR jar](https://github.com/mickleness/aspen-birdcage/wiki/Aspen-XR) can help.) As far as I can tell: the **context** attribute by itself does nothing. However if it is defined then _other_ tags can declare the attribute `context-dependent="true"` to refer to it.
3. **encoding** This optional attribute identifies the file encoding used for imports and exports. For example: if you're exporting data to a 3rd party and they've said they prefer data encoded using "ISO-8859-1" or "UTF-8", then you can declare that here. Each tool may interpret this attribute differently by calling `getCharacterEncoding()` at its discretion. As a rule of thumb: this only affects reading or writing text (or csv) files. An HTML or Excel file probably ignores this attribute. (A zip file may ignore it, but the entries _inside_ that zip file may (?) use it.)

## input

The **input** tag represents something the user selects/enters, and this is passed to the invoked tool as a parameter. It can include the following children tags: `condition`, `option`, `picklist`, `disable`.

### Attributes

1. **name** This required attribute uniquely identifies this input. The value that the user enters into this input is passed to the tool as a parameter with this name. (So in the Java code a developer can call: `getParameter("schoolYear")` to retrieve the input named "schoolYear".)
2. **data-type** This optional attribute should be "string", "integer", "decimal", "date", "boolean". (By default it is assumed to be a string.) This affects the type of object a Java developer will receive (such as `java.lang.String`, `java.lang.Integer`, `java.math.BigDecimal`, `java.sql.Date`, `java.lang.Boolean`). Certain data types should usually be paired with certain display-types, but I'm not sure if this is enforced. (For example: if you have a boolean you probably want a checkbox.)
3. **display-type** This optional attribute should be "text" (for a text field), "checkbox", "select" (for a pulldown menu), "date", "picklist", or "hidden" (to not show at all). (By default it is assumed to be text).
4. **required** This optional boolean attribute indicates whether and input must be populated before the user can run the current tool. By default this is assumed to be "true", so you only need to declare this if you're making an input optional.
4. **default-value** This optional attribute is the default value for this input. This is interpreted in combination with the "default-value-source" attribute.
5. **default-value-source** This optional attribute identifies how the default-value is interpreted. Possible values include "constant", "session" or "current". If this is missing then it is assumed to be "constant", which means the "default-value" attribute is taken as a literal value. If this is "current" then this refers to the UserDataContainer object (for example if `default-value="organization.currentContextOid"` then this is evaluated as `userDataContainer.getOrganization().getCurrentContextOid()`.) If this is "current" then the default-value is evaluated as a field based on the current record (for example `default-value="stdFieldA001"`).

# Examples

This section includes examples **tool-input** XML files.

## Example 1: Autopopulating Inputs Based on Previous Configuration
```
<tool-input> 
   <input name="reportOid" data-type="string" display-type="picklist" display-name="Report ID" default-value-source="session" default-value="sessionPref(pdf-simulator-report-param)">
   <picklist field-id="rptReportId">
    <field id="rptReportId" sort="true" />
    <field id="rptName" />
   </picklist>
  </input>
 </tool-input>
```
### Summary

Some tools can have dozens of complex inputs, and it can be a pain to re-enter them each time. This example shows how to retrieve cached values from your last configuration.

The original motivation here was a procedure that offered a "run in preview" mode feature. The output described what _would_ happen if the procedure saved its changes, and the user can use that information to tweak the inputs. So the expected use case was for the user to repeatedly open up this tool, tweak the inputs, and test it out. But if there are a dozen inputs: this is quite a chore! And it's not just tedious: it's prone to human error. Remembering a dozen technical options is exactly what computers are good at and what people are bad at.

### Explanation

The `default-value-source="session"` attribute means we'll use the user's current session to populate the default value. Your session ends when you log out; so this default value will be unique per user per session.

Each session has a map of values called "session preferences". Here we carved out what should be a pretty unique name: "pdf-simulator-report-param". (This example is based on the PDF simulator portable report.) It's important that our session pref names are unique; if two tools start using the same session pref name: we'll start to see some weird results.

This requires a (very) light Java tweak to make this work. In your tool's Java code you need code resembling:

```
    @Override
    protected void saveState(UserDataContainer userData) throws X2BaseException {
        super.saveState(userData);
        userData.setSessionPref("pdf-simulator-report-param", getParameter("reportOid"));
    }
```

So in the tool-input XML: we read the session pref data, and in the tool's Java code we set the session pref data.

This is not a silver bullet that will make all your inputs infallibly cache-friendly, though. It's important to note that you can't _layer_ defaults.

For example: what happens the first time you run this? The session pref for "pdf-simulator-report-param" will be empty. There's no way in the XML to say: "First check 'pdf-simulator-report-param', and if that's empty set the default to 'XYZ'".

(There are some sophisticated tricks you can do with a `DynamicFormProcedure`, but that's a topic for another day...)

## Example 2: Using Context and Default Values

```
<tool-input context="com.x2dev.sis.model.beans.SisStudent">
  <input name="gradeLevel" data-type="string" display-type="select" display-name="Grade Level">
            <option value="01" display-name="1st Grade" />
            <option value="02" display-name="2nd Grade" />
            <option value="03" display-name="3rd Grade" />
            <option value="04" display-name="4th Grade" />
            <option value="05" display-name="5th Grade" />
    </input>

  <input name="gradeLevel" data-type="string" display-type="select" display-name="Grade Level" context-dependent="true" default-value-source="current" default-value="stdGradeLevel">
            <option value="01" display-name="1st Grade" />
            <option value="02" display-name="2nd Grade" />
            <option value="03" display-name="3rd Grade" />
            <option value="04" display-name="4th Grade" />
            <option value="05" display-name="5th Grade" />
    </input>
 </tool-input>
```
### Summary

That's not a typo: there are two inputs with the name "gradeLevel".

If this XML is invoked from a student's detail page: then the "Grade Level" pulldown will make its default selection based on the current student's grade level.

If this XML is invoked from anywhere else: the pulldown doesn't have a default selection, so the first option ("01") is selected by default.

### Explanation

Let's start by explaining this simpler example:

```
<tool-input>
  <input name="gradeLevel" data-type="string" display-type="select" display-name="Grade Level" default-value-source="current" default-value="stdGradeLevel">
            <option value="01" display-name="1st Grade" />
            <option value="02" display-name="2nd Grade" />
            <option value="03" display-name="3rd Grade" />
            <option value="04" display-name="4th Grade" />
            <option value="05" display-name="5th Grade" />
    </input>
 </tool-input>
```

The **input** tag above ends with two important attributes:

1. `default-value-source="current"` This indicates that the default value for this pulldown is going to be derived from the currently selected record.
2. `default-value="stdGradeLevel"` The value of the field "stdGradeLevel" from the current record becomes the default selection for this pulldown. Here it's important that the values for the pulldown menu items exactly match the values in the "stdGradeLevel" field. For example if the pulldown listed values like "1", "2", "3", "4", "5", but the "stdGradeLevel" field resolved to "01", "02", "03", "04", "05": then Aspen wouldn't find any matches.

This XML will work find if you invoke it from a student's page.

But if you invoke it from any other page Aspen fails to load your input parameters and shows a scary error message:
"A system error has occurred. Contact your system administrator if this problem persists. java.lang.NoSuchMethodException: unknown property 'stdGradeLevel'"

There's room to argue Aspen ought to fail gracefully here, but we can work around this ugly error by adding these attributes:

3. `context="com.x2dev.sis.model.beans.SisStudent"` This attribute (on the **tool-input** tag) sets the context for this tool. We can only set up one context, so this approach only lets us optimize the default selection for one page in Aspen.
4. `context-dependent="true"` This attribute (on the **input** tag) indicates that input should only appear if the user has pulled up a student record. If the user invokes this XML from any other page: this **input** tag is skipped.

So to recap:
If you invoke this XML from a student's page, the **gradeLevel** pulldown's default selection should work great. If you invoke this XML from any other page: the **gradeLevel** pulldown is not present.

But let's suppose we need the **gradeLevel** pulldown in all contexts: what then?

In the original example: we listed an **input** tag with the name "gradeLevel" twice. The first **input** tag is always processed, and the second **input** tag is only processed when the context matches. When the second **input** tag is processed it overwrites the first **input** tag, because names have to be unique.

In this example the two inputs named "gradeLevel" are supposed to resemble each other. But you could modify this approach to use completely different tags. For example:

```
<text name="gradeLevel" value="" content="This procedure will run for all grade levels." />
```

(... but you'd have to modify the Java code to interpret a missing "gradeLevel" input appropriately!)