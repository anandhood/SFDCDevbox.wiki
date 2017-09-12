Salesforce represent standard picklist by StandardValueSet Type.

[StandardValueSet tag will be found here](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/standardvalueset_names.htm)

### Sample Package.xml:

```xml
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
	<types>
		<members>LeadSource</members>
		<members>Salutation</members>
		<members>AccountRating</members>
		<name>StandardValueSet</name>
	</types>
    <version>39.0</version>
</Package>
```