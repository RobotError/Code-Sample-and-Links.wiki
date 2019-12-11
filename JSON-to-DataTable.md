'PUT WORKING CODE HERE
'Input is DataTableName : String (Optional)
'Input is in_JoReponse : JSON Response
'Output is DataTable


Dim joLinq As Newtonsoft.Json.Linq.JObject
Dim daSourceArray As Newtonsoft.Json.Linq.JToken
Dim daTargetArray As Newtonsoft.Json.Linq.JArray = New Newtonsoft.Json.Linq.JArray()	
Dim doRow As Newtonsoft.Json.Linq.JObject

joLinq = Newtonsoft.Json.Linq.JObject.Parse(in_JoReponse)
daSourceArray = joLinq.Descendants().Where(Function(i) TypeOf i Is Newtonsoft.Json.Linq.JArray).First()
''Get JSON in JArray format and go through each JObject items one by one
For Each row As Newtonsoft.Json.Linq.JObject In daSourceArray.children(Of Newtonsoft.Json.Linq.JObject)()
	doRow = New Newtonsoft.Json.Linq.JObject()
	''Iterate through each property of the JObject
	'******************JProperty************************'
	'console.WriteLine(column.name +"-------------" + column.value.tostring)
	''JValue is a direct key and value pair in JSON Reponse. eg., "QueueDefintionId" : 10
	For Each column As Newtonsoft.Json.Linq.JProperty In row.Properties()
		If TypeOf column.value  Is Newtonsoft.Json.Linq.JValue Then
			doRow.Add(column.Name, column.Value)
		End If
		'********************JObject**********************'
		''JObject is a subnode within the JSON Response. e.g. "ProcessingException": {"Reason":"File can not be found.", "Details":null}
		''other subnodes are SpecificContent, QueueDefinition, Robot
		If TypeOf column.value Is Newtonsoft.Json.Linq.JObject Then
			For Each nodeCol As Newtonsoft.Json.Linq.JProperty In column.Value.Children(Of Newtonsoft.Json.Linq.JProperty)
				'console.WriteLine(column.Name+"_"+nodecol.name + "--------------"+ nodecol.value.tostring)
				''Prefix subnode's main name before each property. e.g. "Robot_Name". Here "Name" is the property of Robot Node
				''Another e.g. is, QueueDefinition_Name. Hence Name is the property of QueueDefinition Node
				doRow.Add(column.Name+"_"+nodecol.name,nodecol.Value)
			Next
		End If
		'********************JAarray**********************'
		'JArray is a subnode within the JArray Response. e.g. UserRoles  
		'"UserRoles": [{"UserId": 6, "RoleId": 12,"UserName": null,"RoleName": null,"Id": 31},
        '{"UserId": 6,"RoleId": 13,"UserName": null,"RoleName": null,"Id": 32}]
		'and "RolesList": ["Developer","Publisher"]
		'Join the array elements into one string value separated by Comma
		If TypeOf column.Value Is newtonsoft.Json.Linq.JArray Then
			 'Console.WriteLine("In Array----------------" + String.Join(",",column.Value))
			 doRow.Add(column.Name,String.Join(",",column.Value))
		End If
	Next
	If doRow IsNot Nothing Then
		daTargetArray.Add(doRow)
	End If
Next

'*****************Convert the JSON Array to DataTable*************'
out_Table = Newtonsoft.Json.JsonConvert.DeserializeObject(Of DataTable)(daTargetArray.ToString())
'*****************Set DataTable Name (Optional) *************'
out_table.TableName = in_TableName