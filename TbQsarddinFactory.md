Bundles all the classes together.

Bundles all the classes together.

In this class you will pass all the info collected in qsaraddindefinitions, plus you define the unit scale of the prediction. There is a list of scales already implemented in the toolbox, with the default value and al the possible transformations. Before creating a new unit it&#39;s strongly advised to look at the scales already present. The implemented sc_ales_ are not yet harmonized with the one present into the toolbox, but they have an identifier referred to the current model.

Code 7 method to retrieve scale from modelinfo

```cs
 //methods to return the scale
 //TODO check if scale is returned correctly, add some throwing errors
publicTbScale returnscale(Dictionary\&lt;string, string\&gt; Modelinfo)
 {
if (Modelinfo[&quot;Unit&quot;] == &quot;a-dimensional&quot;)
 {
return (TbScale)newTbRatioScale(TbScale.MolarConcentration, &quot;mol/L&quot;);
 }
//generalize with unit family
if (Modelinfo[&quot;Endpoint&quot;] == &quot;BCF&quot;)
 {
return (TbScale)newTbRatioScale(TbScale.SpecificVolume, Modelinfo[&quot;Unit&quot;]);
 }
if (Modelinfo[&quot;UnitFamily&quot;] == &quot;Mass concentration&quot;)
 {
return (TbScale)newTbRatioScale(TbScale.MassConcentration, Modelinfo[&quot;Unit&quot;]);

 }

if (Modelinfo[&quot;Classes&quot;] != &quot;?&quot;)
 {
string[] classes = Modelinfo[&quot;Classes&quot;].Split(new[] { &quot;;&quot; }, StringSplitOptions.None); ;
returnnewTbOrdinalScale(Modelinfo[&quot;tag&quot;], Modelinfo[&quot;UnitFamily&quot;], Guid.Parse(Modelinfo[&quot;ClassesGUID&quot;]), classes);
 }

if (Modelinfo[&quot;Unit&quot;] == &quot;Unknown&quot;| Modelinfo[&quot;Unit&quot;] == &quot;no Unit&quot;)
 {

returnTbRatioScale.EmptyRatioScale;
 }
//TODO add the correct tag
returnnewTbRatioScale(Modelinfo[&quot;tag&quot;], Modelinfo[&quot;UnitFamily&quot;], Guid.Parse(Modelinfo[&quot;ClassesGUID&quot;]), Modelinfo[&quot;Unit&quot;]);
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

privatereadonlyDictionary\&lt;string, string\&gt; Modelinfo;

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
return&quot;VEGA ADI&quot;;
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

publicIReadOnlyList\&lt;string\&gt;EndpointLocation { get; }

publicTbScaleScaleDeclaration { get; }

publicIReadOnlyList\&lt;QsarDescriptorInfo\&gt; XDescriptors { get; privateset; }

publicstringQmrfLocation { get; privateset; }

publicTbQsarStatisticsStatistics
{
get
{
returnQsarAddinDefinitions.M4RatioModelStatistics;
 }
 }

publicTbQsarAddinFactory(Dictionary\&lt;string, string\&gt; Modelinfo)
 {
this.Modelinfo = Modelinfo;

Flags = TbObjectFlags.None;
//Here should be extracted from data
ObjectId = newTbObjectId(&quot;VEGA - &quot;+ Modelinfo[&quot;Modelname&quot;], newGuid(Modelinfo[&quot;Guid&quot;]), newVersion(1, 0));
ObjectAbout = QsarAddinDefinitions.GetM4ObjectAbout(Modelinfo);
EndpointLocation = newList\&lt;string\&gt;()
 {
Modelinfo[&quot;Endpoint location1&quot;],
Modelinfo[&quot;Endpoint location2&quot;]
 };
//deal with not reported duration key
Tuple\&lt;string, TbData\&gt; durationKeyValuePair = newTuple\&lt;string, TbData\&gt;(&quot;Duration&quot;, newTbData(newTbUnit(TbScale.EmptyRatioScale.Name, string.Empty), newdouble?(0.0)));
if (Modelinfo[&quot;Duration(unit)&quot;] != &quot;&quot;)
 {
 durationKeyValuePair = newTuple\&lt;string, TbData\&gt;(&quot;Duration&quot;, newTbData(newTbUnit(TbScale.Time.Name, Modelinfo[&quot;Duration(unit)&quot;]),
double.Parse(Modelinfo[&quot;Duration(value)&quot;])));
 }
// define metadata for the endpoint tree hierachy
Metadata = newTbMetadata((IReadOnlyDictionary\&lt;string, string\&gt;)QsarAddinDefinitions.getMetaDataValues(Modelinfo), (IReadOnlyDictionary\&lt;string, TbData\&gt;)newDictionary\&lt;string, TbData\&gt;()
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
publicPredictionAddin(TbDatavalue, TbMetadata metadata, IReadOnlyDictionary\&lt;TbObjectId, TbData\&gt; xDescriptorsValues)
 {
Value = value;
Metadata = metadata;
XDescriptorsValues = xDescriptorsValues.ToDictionary(kvp =\&gt; kvp.Key, kvp =\&gt; kvp.Value);
 }

publicTbDataValue { get; }

publicTbMetadataMetadata { get; }

publicIReadOnlyDictionary\&lt;TbObjectId, TbData\&gt; XDescriptorsValues { get; }
 }
} 

```