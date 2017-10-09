# Welcome to the confetti user guide!

This guide will walk you through the Confetti Schema Language (CSL) and the interface to the Confetti JQuery plugin. The CSL will help you understand how Confetti maps the visual elements to the data fields as well as to construct the data in the form that can be rendered intelligently by the Confetti engine.

## The Confetti Schema Language

The Confetti Schema Language describes the structure and field types of data to be rendered in a visual form for editing by the user. At a high level, a Confetti data structure consists of a group of fields. A field has a name, a label, an optional flag and has one of these types:
 
1. string
2. integer
3. float
4. boolean
5. date
6. cron
7. enum
8. list

Structure
---------
The following diagram shows how data is structured in Confetti. A list may be viewed as a container for a group of fields. Each group of fields may be occur one or more times in the data. 

![](https://github.com/rtansf/confetti/blob/master/structure.png)


Mapping of types to visual elements
-----------------------------------
* The string, integer and float fields are rendered as standard text input elements.
* A boolean field is rendered as a dropdown with a choice of 'true' and 'false' values.
* A date field is rendered as standard text input but presents a date-picker when editing a date value.
* A cron field is rendered as a special widget allowing the user to enter crontab schedules.
* An enum field is rendered either as an autocomplete text input element, a dropdown or a multiselect list. This depends on whether the enum field may have multiple selections and also on the number of possible values. If an enum field may have multiple selections it is rendered as a multiselect list. If it allows only one value to be selected and the number of possible values is less than 10, it it rendered as a dropdown, otherwise it is rendered as an autocomplete input box.
* A list is simply a container for one of more fields. Confetti supports an arbitrary level of nesting of lists.
