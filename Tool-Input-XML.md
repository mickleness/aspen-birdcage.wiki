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

<!--
  Each input element represents one input parameter.
  
    default-value-source - an optional source to the default value; used if the default value is
      from an alternate source (i.e., not one of the "built-in" default value keywords, like
      "today")
    context-dependent - if true, the element will only be displayed in contexts matching the context
      attribute of the parent report-input
    required - if true, the report will not be executed until a value has been provided for the
      input; note that if the input element is disabled, this validation does not take place
    preference-key - a system preference key to decide the criteria to match in order to display the
       input.
    preference-value - the preference value to match in order to display the input.
    org-attributes-dictionary-id - required if the display-type is "orgAttributes"; this attribute
       specifies the ID of the extended dictionary used to define the Organization Attributes records
       to use as the source of this input parameter
    org-attributes-display-alias - required if the display-type is "orgAttributes"; this attribute
       specifies the value from the Organization Attributes record to display to the user in the input
       parameter
    org-attributes-value-alias - required if the display-type is "orgAttributes"; this attribute
       specifies the value from the Organization Attributes record to submit as the value of the input
       parameter
-->
<!ELEMENT input (condition*, option*, picklist?, disable*)>

<!ATTLIST input
          name                  CDATA   #REQUIRED
          data-type             (string|integer|decimal|date|boolean) "string"
          display-type          (text|checkbox|select|date|picklist|reference|school|textarea|hidden|org|orgAttributes) "text"
          reference-table       CDATA   #IMPLIED
          display-name          CDATA   #REQUIRED
          default-value         CDATA   #IMPLIED
          default-value-source  (parent|session|sql|preference|constant) #IMPLIED
          context-dependent     (true|false) "false"
          required              (true|false) "true"
          preference-key        CDATA   #IMPLIED
          preference-value      CDATA   #IMPLIED
          org-attributes-dictionary-id  CDATA   #IMPLIED
          org-attributes-display-alias  CDATA   #IMPLIED
          org-attributes-value-alias    CDATA   #IMPLIED>

# Examples

This section includes examples **tool-input** XML files.

## Example 1: Using Context and Default Values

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