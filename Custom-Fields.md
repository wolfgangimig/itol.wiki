## Limited Access via API to Custom Fields
Redmine allows to add custom fields to issue forms e.g. to assign the costs for a solution. This fields can define default values and select lists and their visibility can be constrained to specific issue types or user roles. 

Unfortunately, using custom fields is very limited via Redmine API. Only administrators can read custom field properties, like type (text, date, list, number,...), minimum or maximum length, possible values etc. I assume that the reason for this limitation is that default values or select lists might contain data, that normal users should not be able to read. 

Another limitation is encountered, when you try to find out, which projects a custom field can be used for. The API does not return this information.

## Custom Fields in ITOL

### asdfasdf
