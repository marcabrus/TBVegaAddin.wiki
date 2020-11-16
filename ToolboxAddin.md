Here you just need to instantiate all the factories (singles QSAR models) you want to implement. Here you can chose which model activate or not.

I have chosen to store all the information to activate a new QSAR model in a CSV file and then parse it into the class Toolboxaddin, because it&#39;s easy to modify the file without any need to recompile everything.

![](RackMultipart20200826-4-wvvtcy_html_8af016d4c38c3482.png)

_Figure 4 Screenshot of the spreadsheet used to store all the info regarding VEGA models_

Code 4 Vega activation of all factories:


```cs
namespaceVegaAddins
{
publicclassVegaAddin : IToolboxAddin
{

publicIEnumerable<ITbObjectFactory> GetToolboxObjectFactories()
 {
List<Dictionary<string, string>> VegaModels = RetrieveModelInfo(System.IO.Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().Location));
List<ITbObjectFactory> tbObjectFactoryList = newList<ITbObjectFactory>();
foreach (Dictionary<string, string> model inVegaModels.Where(f => f["UnitFamily"]!=""))

//EXCLUDE CLASSIFICATION MODELS

 tbObjectFactoryList.Add((ITbObjectFactory)newTbQsarAddinFactory(model));

return (IEnumerable<ITbObjectFactory>)tbObjectFactoryList;

 }
privateList<Dictionary<string, string>> RetrieveModelInfo(string path)
 {
string csvpath = path + "/Vega Models.txt";
//retrieve from CSV
var lines = File.ReadAllLines(csvpath);

//1. Read all headers
string[] columnHeaders = lines[0].Split(&#39;\t&#39;);

//2. Instantiate your end result variable.
List<Dictionary<string, string>> Models = newList<Dictionary<string, string>>();

////3. create the bridge between java and cr to get more info N.B. THIS IS IF YOU WANT TO EXTRACT INFO FROM INSILICOCORE

 //3. Process all lines (except the header row!)
foreach (var line in lines.Skip(1))
 {
//3.1 Instantiate the resulting dictionary
var newDict = newDictionary<string, string>();

//3.2 Split the data
var cells = line.Split(&#39;\t&#39;);

//3.3 Add an entry for each retrieved header.
for (int i = 0; i < columnHeaders.Length; i++)
 {
 newDict.Add(columnHeaders[i], cells[i]);
 }

Models.Add(newDict);

 }
returnModels;
 }
 }

 }

```