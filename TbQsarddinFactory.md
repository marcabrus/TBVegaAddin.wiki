Bundles all the classes together.

In this class you will pass all the info collected in qsaraddindefinitions, plus you define the unit scale of the prediction. There is a list of scales already implemented in the toolbox, with the default value and al the possible transformations. Before creating a new unit it&#39;s strongly advised to look at the scales already present. The implemented sc_ales_ are not yet harmonized with the one present into the toolbox, but they have an identifier referred to the current model.

Code 7 method to retrieve scale from modelinfo

```cs
 //methods to return the scale
 //TODO check if scale is returned correctly, add some throwing errors
publicTbScale returnscale(Dictionary<string, string> Modelinfo)
 {
if (Modelinfo["Unit"] == "a-dimensional")
 {
return (TbScale)newTbRatioScale(TbScale.MolarConcentration, "mol/L");
 }
//generalize with unit family
if (Modelinfo["Endpoint"] == "BCF")
 {
return (TbScale)newTbRatioScale(TbScale.SpecificVolume, Modelinfo["Unit"]);
 }
if (Modelinfo["UnitFamily"] == "Mass concentration")
 {
return (TbScale)newTbRatioScale(TbScale.MassConcentration, Modelinfo["Unit"]);

 }

if (Modelinfo["Classes"] != "?")
 {
string[] classes = Modelinfo["Classes"].Split(new[] { ";" }, StringSplitOptions.None); ;
returnnewTbOrdinalScale(Modelinfo["tag"], Modelinfo["UnitFamily"], Guid.Parse(Modelinfo["ClassesGUID"]), classes);
 }

if (Modelinfo["Unit"] == "Unknown"| Modelinfo["Unit"] == "no Unit")
 {

returnTbRatioScale.EmptyRatioScale;
 }
//TODO add the correct tag
returnnewTbRatioScale(Modelinfo["tag"], Modelinfo["UnitFamily"], Guid.Parse(Modelinfo["ClassesGUID"]), Modelinfo["Unit"]);
 }
 }
} 

```cs|

![](RackMultipart20200826-4-wvvtcy_html_79c0ad1fa8401f39.png)

_Figure 6 List of all the scales present into the ToolBox_

![](RackMultipart20200826-4-wvvtcy_html_a87464f0d5491fbc.png)

_Figure 7 List of the prefererred units as enumerated into the ToolBox_

**Code 8** class

```cs
namespaceVegaAddins.Qsar
{
publicclassTbQsarAddinFactory : ITbQsarFactory, ITbObjectFactory, ITbObjectFactoryDomain
{

privatereadonlyDictionary<string, string> Modelinfo;

publicTbObjectFlagsFlags { get; }

publicQsarFlagsQsarFlags
{
get
{
returnQsarFlags.None;
 }
 }

publicTbObjectIdObjectId { get; }

publicTbObjectAboutObjectAbout { get; }

publicstringClientDomainExplainer
{
get
{
return"VEGA ADI";
 }
 }

publicTbMetadataMetadata { get; }

publicstringAgreementInfo
{
get
{
return (string)null;
 }
 }

publicstringReportDisclaimer
{
get
{
return (string)null;
 }
 }

publicIReadOnlyList<string>EndpointLocation { get; }

publicTbScaleScaleDeclaration { get; }

publicIReadOnlyList<QsarDescriptorInfo> XDescriptors { get; privateset; }

publicstringQmrfLocation { get; privateset; }

publicTbQsarStatisticsStatistics
{
get
{
returnQsarAddinDefinitions.M4RatioModelStatistics;
 }
 }

publicTbQsarAddinFactory(Dictionary<string, string> Modelinfo)
 {
this.Modelinfo = Modelinfo;

Flags = TbObjectFlags.None;
//Here should be extracted from data
ObjectId = newTbObjectId("VEGA - "+ Modelinfo["Modelname"], newGuid(Modelinfo["Guid"]), newVersion(1, 0));
ObjectAbout = QsarAddinDefinitions.GetM4ObjectAbout(Modelinfo);
EndpointLocation = newList<string>()
 {
Modelinfo["Endpoint location1"],
Modelinfo["Endpoint location2"]
 };
//deal with not reported duration key
Tuple<string, TbData> durationKeyValuePair = newTuple<string, TbData>("Duration", newTbData(newTbUnit(TbScale.EmptyRatioScale.Name, string.Empty), newdouble?(0.0)));
if (Modelinfo["Duration(unit)"] != "")
 {
 durationKeyValuePair = newTuple<string, TbData>("Duration", newTbData(newTbUnit(TbScale.Time.Name, Modelinfo["Duration(unit)"]),
double.Parse(Modelinfo["Duration(value)"])));
 }
// define metadata for the endpoint tree hierachy
Metadata = newTbMetadata((IReadOnlyDictionary<string, string>)QsarAddinDefinitions.getMetaDataValues(Modelinfo), (IReadOnlyDictionary<string, TbData>)newDictionary<string, TbData>()
 {
 {
 durationKeyValuePair.Item1,
 durationKeyValuePair.Item2
}
 });
this.ScaleDeclaration = returnscale(Modelinfo);

 }
```

PredictionAddin

defines the data that will be carried out with the prediction like metadata or descriptor values.

Code x

```cs
 publicclassPredictionAddin : ITbPrediction
{
publicPredictionAddin(TbDatavalue, TbMetadata metadata, IReadOnlyDictionary<TbObjectId, TbData> xDescriptorsValues)
 {
Value = value;
Metadata = metadata;
XDescriptorsValues = xDescriptorsValues.ToDictionary(kvp => kvp.Key, kvp => kvp.Value);
 }

publicTbDataValue { get; }

publicTbMetadataMetadata { get; }

publicIReadOnlyDictionary<TbObjectId, TbData> XDescriptorsValues { get; }
 }
} 

```