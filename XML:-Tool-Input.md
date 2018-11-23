This page discusses Aspen's tool-input XML.

Note this is not meant to be a complete guide, and the information presented here is not vetted by or approved by Follett. This is meant to a community-driven wiki page.

# Summary

Any tool in Aspen (which can be a report, procedure, import, or export) includes an optional XML file that sets up the input parameters for that tool. This can include checkboxes, pulldowns, dates, picklists, text fields, labels, tabs, and groups.

The page presents a series of sample XML snippets you can use to help compose your own input parameters.

Every **input** tag controls one piece of user-defined input. This can come in a variety of forms discussed below (dates, text fields, checkboxes, etc.). Each **input** tag has a **name** attribute, and in the Java code that accompanies the tool: that parameter can be accessed by calling ```getParameter(inputName)```.

## Date Inputs

This is a sample input for ```display-type="date"```:

```<input name="myDate" data-type="date" display-type="date" display-name="Date" default-value="today" />```

The **default-value** attribute can be:
1. "today"
2. "firstOfMonth"
3. "firstOfWeek"
4. "lastOfMonth"
5. "lastOfWeek"
6. "districtYearEnd"
7. "districtYearStart"

The Java code that accompanies this tool can call:
```
PlainDate dateParam = (PlainDate) getParameter("myDate");
```

## Checkbox Inputs

This is a sample input for ```display-type="checkbox"```:

```
 <input name="excludeExcused" data-type="boolean" display-type="checkbox" display-name="Exclude excused" default-value="true" />
```

The Java code that accompanies this tool can call:
```
Boolean excludeExcusedParam = (Boolean) getParameter("excludeExcused");
```

## Text Field Inputs

This is a sample input for ```display-type="text"```, which presents the user with a text field:
```
 <input name="emailRecipients" data-type="string"  display-type="text" display-name="Email to" required="false" default-value="" />
```

The Java code that accompanies this tool can call:
```
String emailParam = (String) getParameter("emailRecipients");
```

Note that by default the **required** attribute is assumed to be **true**. If this input is flagged as required and the user leaves it empty: they will see an error if they click the "Run" button. (But if the user types so much as a space in the text field: that makes it OK, because it's no longer empty.)

## Select Inputs (Pulldowns)

A ```display-type="select"``` presents the user with a fixed set of responses in a pulldown menu. Internally this can be backed by strings, integers, or booleans.

### Strings

This is a sample input for a **select** that stores its value as a string:

```
 <input name="saveBehavior" data-type="string" display-type="select" display-name="Save Behavior" default-value="saveNever" required="true">
  <option value="saveNever" display-name="Don't Save Any Changes" />
  <option value="saveAlways" display-name="Save All Possible Changes" />
  <option value="saveZeroErrors" display-name="Only Save If Error-Free" />
 </input>
```

The Java code that accompanies this tool can call:
```
String saveBehaviorParam = (String) getParameter("saveBehavior");
```

### Integers

This is a sample input for a **select** that stores its value as an integer:

```
 <input name="queryBy" data-type="integer" display-type="select" display-name="Attendance to include" default-value="1">
  <option value="0" display-name="Absences" />
  <option value="1" display-name="Tardies" />
  <option value="2" display-name="Dismissals" />
 </input>
```

The Java code that accompanies this tool can call:
```
Integer queryParam = (Integer) getParameter("queryBy");
```

### Booleans
This is a sample input for a **select** that stores its value as a boolean:

```
 <input name="homeLanguageFilter" data-type="boolean" display-type="select" display-name="Filter by language" >
  <option value="0" display-name="All"/>
  <option value="1" display-name="Enter below"/>
 </input>
```

The Java code that accompanies this tool can call:
```
Boolean filterParam = (Boolean) getParameter("homeLanguageFilter");
```

## Reference (Pulldowns)

A ```display-type="reference"``` input is a pulldown that lists values from a reference table. This is a sample that lists grade levels:

```
 <input name="startGrade" data-type="string" display-type="reference" display-name="Starting Grade:" reference-table="rtbGradeLevel" required="false" />
```

The Java code that accompanies this tool can call:
```
String gradeLevelParam = (String) getParameter("startGrade");
```

This String will come back as the grade level the user sees in the pulldown: "01", "06", "12", etc.

Many schools have hundreds of reference tables, and schools can have unique reference tables... so we can't list all the possible reference tables here.

Here are steps to identify possible reference tables you can list here:
1. Open Aspen in District view
2. Select the "Global" tab
3. Select "All" in the sidebar
5. Select "Reference Table"
6. Right-click any link in the table and select "Copy Link Location"

It will resemble something like:
```
javascript:doParamSubmit(2100, document.forms['contextListForm'], 'rtbDiplomaType')
```

Copy the last string (including any spaces), and paste it into the ```reference-table="rtbDiplomaType"``` attribute.

## Picklists

A ```display-type="picklist"``` input can open a popup window that lists tables of values to choose from. This is a sample picklist:

```
   <input name="contextOid" data-type="string" display-type="picklist" display-name="School Year:">
       <picklist field-id="ctxSchoolYear">
           <field id="ctxSchoolYear" sort="true" />
           <field id="ctxContextName" />
       </picklist>
   </input>
```

The ```field-id="ctxSchoolYear"``` indicates the text the user sees in the parent window. The inner field tags indicate which fields are visible in the popup window.

In the Java code we can retrieve the oid of the CTX and the CTX record itself by calling:
```
String ctxOid = (String) getParameter("contextOid");
DistrictSchoolYearContext ctx = (DistrictSchoolYearContext) getBroker().getBeanByOid(DistrictSchoolYearContext.class, ctxOid);
```

## `tool-input` Attributes

The `tool-input` tag is the root tag. Here are some possible attributes to use with this tag.

### `refresh`

This optional attribute indicates the parent window should refresh when this tool completes. You should generally use this attribute as `refresh="0"`. The number here refers to the action ID that the parent window receives. A zero is a generic refresh. Occasionally Aspen developers may use a more specific ID, but that's because they have insider knowledge about which events the parent page supports.

### `context`

This optional attribute identifies the type of record a procedure is typically run from. This must be a fully qualified classname, such as `context="com.x2dev.sis.model.beans.SisStudent"`. (What if you don't know what the classname of a record is? That's beyond the scope of this page, but the [Aspen-XR jar](https://github.com/mickleness/aspen-birdcage/wiki/Aspen-XR) can help.) As far as I can tell: the **context** attribute by itself does nothing. However if it is defined then _other_ tags can declare the attribute `context-dependent="true"` to refer to it.

### `encoding`

This optional attribute identifies the file encoding used for imports and exports. For example: if you're exporting data to a 3rd party and they've said they prefer data encoded using "ISO-8859-1" or "UTF-8", then you can declare that here. Each tool may interpret this attribute differently by calling `getCharacterEncoding()` at its discretion. As a rule of thumb: this only affects reading or writing text (or csv) files. An HTML or Excel file probably ignores this attribute. (A zip file may ignore it, but the entries _inside_ that zip file may (?) use it.)

# Examples

This section includes sample **tool-input** XML files.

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