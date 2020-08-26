# Vega Implementation

This document describes the experience of developing a plugin with QSAR toolbox SDK.

The example provided is the docking of a java application (VEGA) into the QSAR Toolbox, in order to use QSAR predictions of several endpoints in data gap filling.

This document will provide the necessary information in order to build a plugin form the scrach.

The topics of this report will cover:

-Use cases of SDK

-Software environment for SDK

-description of the implemented classes

-explanation of the the fields imported in the TB

## Use cases of SDK

It&#39;s not always needed to develop a plugin for the QSAR toolbox, if you want to ad a new QSAR model ([https://qsartoolbox.org/resources/qsars/](https://qsartoolbox.org/resources/qsars/)), or a new Profiler ([https://qsartoolbox.org/resources/profilers/](https://qsartoolbox.org/resources/profilers/)) or a Calculator (i.e. molecular descriptor, physchem properties etc.), there are already built in wizards that let you build custom tools with the TB IDE.

QSAR wizard Example:

The built-in wizard present in the toolbox is meant to be used when you have developed a QSAR model using a linear equation and the used descriptors (calculators) already implemented in the toolbox.

In order to get the list of possible calculators you should open the toolbox go to settings (the cog in the upper right corner of toolbox home) go to modules ad look at all the possible 2D and 3D calculators.

![](RackMultipart20200826-4-wvvtcy_html_b080314eca73de5.gif) ![](RackMultipart20200826-4-wvvtcy_html_521a691259a50a4f.png)

_Figure 1 position of 2d and 3d calculators used for QSAR equation_

If you don&#39;t have the proper molecular descriptor, or the algorithm is more complex than a simple linear regression, you can&#39;t use this wizard, and you need to rely to external software, or external services.

Moreover, built in applicability domain is a kind of profiler, but sometimes could be more complex or based on different algorithms, and since is one of the standard requirements in order to fulfil OECD principles you are forced to develop your tool as a plugin.

# Section to fill for a working QSAR model

The mandatory information in order to build a QSAR modela re basically the same as the wizard, and they are devoted to have a qsar prediction that can be accepted for regulatory use.

## Important sections - mandatory for correct work of the QSAR

- The QSAR title;
- The endpoint and respective the unit of the endpoint
- The mathematical equation/Software used

## Additional sections – not mandatory for correct work of the QSAR but recommended according the five OECD principles\*

- Domain could be defined;
- Training set/test set could be imported along with statistic information
- Additional QMRF information could be added too (such as author, dependent variables, description of the algorithm etc.)

# VEGA EXAMPLE

# Developer perspective:

![](RackMultipart20200826-4-wvvtcy_html_47b6691f17981922.png)

_Figure 2 Example of Software development cycle_

Usually when you try to develop any application you need to follow a software development life cycle, in order to not leave behind important task and be forced to start again from the beginning.

## Analyse user requirements:

The purpose of a QSAR plugin is to have QSAR models not available in the default version of the toolbox (VEGA models), and provide all the documentation to make them useful for regulatory uses.

### Requirements:

### Standard requirements for the plugin

- SDK **QSAR toolbox SDK** this is the software development kit provided by LMC. It&#39;s a visual studio project that contains the commented source code of the API developed to make possible to develop plugins for the toolbox, and an example for each kind of plugin, in order to understand a real case plugin.
- IDE: **Visual studio** (after 2017 version) the SDK should be run as a Visual Studio Solution, and contains several projects for each library, that should be compiled in order to test the plugin. It should be a version that supports at least C# 7.0 meaning that the Visual Studio version should be not older than 2017.
- Coding language: QSAR toolbox 4.4 will be based on **.NET framework 4.7.** This implies that the plugin should be compiled in 4.7 in order to be compatible with the API libraries contained in TB installation.

### Vega specific requirements

- Java jdk: Vega is a software owned by Mario Negri Institute for Pharmacological Sciences, It is QSAR models container that produce predictions as excel file or as pdf reports starting from single smiles or smi or sdf files.
- Jninet libraries: these libraries can be used to build a proxy between a software coded in Java and a .NET framework programming language (C#)

**Note:** jninet libraries work in a x64 S.O. version, this means that you should have installed a x64 jre also in the end user software environment.

### Source code management/version control

Source code management is one of the most important thing in the software development. Without version control it would be almost impossible for team of developers to make changes in the same code base in sync without conflicts in the code. With version control it is always possible to revert the code base to an old stage if for example the change that was made corrupted the code in any way. The service used for version control for this case was **bitbucket**.

## Design the program

The application must be built via the SDK provided by LMC. The SDK is coded in C#, this means that the libraries used must be coded in C# or proxified. You should also check if your software environment supports the development of the plugin and what are the relative libraries you need.

In our case the min question was to understand how to enable communication between a software coded in JAVA (VEGA) with a software coded in C# (Toolbox) (i.e. how to pass the prediction and required information to the TB).

Different solutions have been considered:

- Parse a csv from existing CLI (versione svilupata da alberto) Is it possible to call in background a command line version of VEGA that will generate a csv with the predictions and then parse the obtained csv.
- Build a CLI that print on screen the results an then redirect the standard output on the application.
- Use some libraries that makes a bridge between JVM and CLR through JNI. (Jni4net)

All the three solutions have been tested and the faster and complete solution was the last one.

Jninet was not only faster, but let you pass with a single call the entire set of information required (prediction, reliability assessment, indices of applicability domain, etc.) and required just the development of basic java API.

![](RackMultipart20200826-4-wvvtcy_html_48c416e969e9cdaa.png)

_Figure 3 Graphical representation of the jninet workfow_

## JAVA SIDE: API development

The API developed were basic and were constituted by only two objects: **VegaDockObject** and **AdiArray**. These objects were enough simple to be easily passed through JNI.

The info contained in **VegaDockObject** are the following:

- **model** : A string containing the name of the model;
- **Smiles** : A string containing the smiles string used for the prediction;]
- **prediction** : A string containing the the output of the model. Usually before deriving a model a model several transformation are applied in order to normalize the distribution of the data (log, inverse of log, square root, mg to mmol etc.). This value is still in the unit used for deriving the model and need to be transformed;
- **assessment** : A string containing the assessment of the model. The assessment of the model is the prediction transformed to the official unit of the endpoint (or the experimental value where available) and in brackets the reliability of the predition (applicability domain assessment);
- **assessment\_verbose** : A string containing the assessment of the model along with basic explanation of the assessment and what are the possible critical points regarding the ADI;
- **Experimental** : A string containing the experimenta value taken from the training set, where available;
- error: A string containing the possible errors that can be occurred running the model;
- **ADI** : A string containing the applicabilty domain index of the prediction;
- **Similar\_molecules\_index** : A string containing the indexes of the 5 most similar molecules to the target, taken from the training set, separated by semicolon;
- **Similar\_molecules\_smiles** : A string containing the SMILES strings of the 5 most similar molecules to the target, taken from the training set, separated by semicolon;

The info contained in **ADIArray** are the applicability domain index (ADI) and the list of the single component used to the rive the index. The applicability domain of predictions is assessed using an Applicability Domain Index (ADI) that has values from 0 (worst case) to 1 (best case). The ADI is calculated by grouping several other indices, each one taking into account a particular issue of the applicability domain. Most of the indices are based on the calculation of the most similar compounds found in the training and test set of the model, calculated by a similarity index that consider molecule&#39;s fingerprint and structural aspects (count of atoms, rings and relevant fragments).

Here you can find a list of the most common indices used to derive ADI:

- **Similar molecules with known experimental value.** This index takes into account how similar are the first X most similar compounds found.

- **Accuracy of prediction for similar molecules.** It checks if the predictions for the similar compunds are accurate

- **Atom Centered Fragments similarity check.** This index takes into account the presence of one or more fragments that aren&#39;t found in the training set, or that are rare fragments.

- **Model descriptors range check.** This index checks if the descriptors calculated for the predicted (when the model is based on descriptors).

The second passage was to use proxygen (a development tool that defines and generates Java and .NET proxies). After the execution of the exe, you will obtain a .dll library that contains all the definitions of the compiled objects in C#. This .dll can be used in a .NET application.

Once you have generated the dll you can call all the java methods from c#.

Code 1 this example shows a method that convert the java object **VegaDockObject** into a dictionary :
```cs
public Dictionary<string, string> RetrieveModelPreD(ITbBasket target, Dictionary<string, string> Modelinfo) 

{ 

Dictionary<string, string> ModelPred = new Dictionary<string, string>(); 

if (IsDisconnected(target)) 

{ 

ModelPred.Add("error", "Unable to run the model. SMILES provided is a Disconnected Structure"); 

return ModelPred; 

} 



string tag = this.Modelinfo["tag"]; 

var setup = new BridgeSetup(false); 

// (System.Reflection.Assembly.GetExecutingAssembly().Location) take the path where the the jars are stored, usuallly is the folder where the addin is deployed 

setup.AddAllJarsClassPath(System.IO.Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().Location)); 

Bridge.CreateJVM(setup); 

Bridge.RegisterAssembly(typeof(VegaDockObject).Assembly); 

VegaDockObject vdo = new VegaDockObject(); 

vdo.run(tag, target.Chemical.Smiles); 

if (vdo.error.length() != 0) 

{ 

ModelPred.Add("error", vdo.error); 

return ModelPred; 

} 

ModelPred.Add("prediction", vdo.prediction); 

ModelPred.Add("assessment", vdo.assessment); 

ModelPred.Add("assessment_verbose", vdo.assessment_verbose); 

ModelPred.Add("Experimental", vdo.Experimental); 

ModelPred.Add("ADI", vdo.ADI); 

ModelPred.Add("Similar_molecules_index", vdo.Similar_molecules_index); 

ModelPred.Add("Similar_molecules_smiles", vdo.Similar_molecules_smiles); 

return ModelPred; 

}
```

#

#

## .NET SIDE: SDK utilisation

The SDK provided by LMC contains the source code of the API, with some info about the classes developed, and a set of examples that can used to understand how to code for a plugin.

The reported examples are:

1. **Parameter calculator: &quot;(Test) Characters count&quot;**

  - calculate count of characters in SMILES

1. **Profiler: &quot;(Test) ONS atoms&quot;**

  - Categories: Has oxygen; Has nitrogen; Has sulfur

1. **Metabolism simulator &quot;(Test) ONS-Carbons&quot;**

  - If SMILES contains „O&quot; return x metabolites OC\&lt;1-x\&gt;, where x=count of „O&quot; in SMILES
  - If SMILES contains „N&quot; return y metabolites NC\&lt;1-y\&gt;, where y=count of „N&quot; in SMILES
  - If SMILES contains „S&quot; return z metabolites NC\&lt;1-z\&gt;, where z=count of „S&quot; in SMILES
  - Otherwise no metabolites.

1. **QSAR: &quot;(Test) LC50&quot;**

  - Predict LC50 for Pimephales promelas = – 2.16 – 0.723 \* log Kow, log(mol/L)

The solution (.sln) provided for the compilation of the files in visual studio let you produce a .dll that contains all 4 examples. once you put the dll you can run from the toolbox the 4 example provided.

Focusing on the fourth example, the QSAR implementation, is a simple linear regression that takes as parameter log KOW calculated by the toolbox.

Code 2 Example provided by LMC on how to perform a prediction via SDK

```cs
  public TbScalarData Calculate(ITbBasket target)
        {
            var targetLogKow =
                target.WorkTask.CalcService.CalculateParameter(_logKowDescriptor.Descriptor, null, target);

            //throw if task is canceled to not return wrong results
            target.WorkTask.TbToken.ThrowIfCancellationRequested();

            if (targetLogKow?.Value == null)
                return null;
            var predictedValue = -2.16 - 0.723 * targetLogKow.Value.Value;
            return new TbScalarData(_qsarUnit, predictedValue);

```

Applicability domain is based on range boundary of logKOW (-1.31\&lt;logKOW\&lt;6.2):

Code 3 Example provided by LMC on how to perform an applicability domain Check via SDK

```cs
public TbDomainStatus CheckDomain(ITbBasket basket)
        {
            var chemLogKow = basket.WorkTask.CalcService.CalculateParameter(_logKowDescriptor.Descriptor, null, basket);
            if (chemLogKow?.Value == null)
                return TbDomainStatus.Undefined;
            if (chemLogKow.Value.Value > -1.31 && chemLogKow.Value.Value < 6.2)
                return TbDomainStatus.InDomain;
            return TbDomainStatus.OutOfDomain;
        }

```
Analysing the example, it&#39;s easy to understand what are the required classes to build a successful plugin via SDK.

## Required classes for the docking

## A classical QSAR plugin node consists of four basic classes:

1. **Toolbox Addin** - A C# assembly/module that implements IToolboxAddin (which provides a list of IObjectFactory Toolbox objects).
2. **Toolbox Instance** (TbQsarAddinFactory) - Prepared Instance : Bundles all the classes together.
3. The **QsarAddinDefinitions** (not mandatory) Info about the model
4. **PredictionAddin** defines the data that will be carried out with the prediction , and the domain definer
5. **QsarAddin** the class where you perform the operation (and where you need to bind possible external software)

## ToolboxAddin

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

publicIEnumerable\&lt;ITbObjectFactory\&gt; GetToolboxObjectFactories()
 {
List\&lt;Dictionary\&lt;string, string\&gt;\&gt; VegaModels = RetrieveModelInfo(System.IO.Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().Location));
List\&lt;ITbObjectFactory\&gt; tbObjectFactoryList = newList\&lt;ITbObjectFactory\&gt;();
foreach (Dictionary\&lt;string, string\&gt; model inVegaModels.Where(f =\&gt; f[&quot;UnitFamily&quot;]!=&quot;&quot;))

//EXCLUDE CLASSIFICATION MODELS

 tbObjectFactoryList.Add((ITbObjectFactory)newTbQsarAddinFactory(model));

return (IEnumerable\&lt;ITbObjectFactory\&gt;)tbObjectFactoryList;

 }
privateList\&lt;Dictionary\&lt;string, string\&gt;\&gt; RetrieveModelInfo(string path)
 {
string csvpath = path + &quot;/Vega Models.txt&quot;;
//retrieve from CSV
var lines = File.ReadAllLines(csvpath);

//1. Read all headers
string[] columnHeaders = lines[0].Split(&#39;\t&#39;);

//2. Instantiate your end result variable.
List\&lt;Dictionary\&lt;string, string\&gt;\&gt; Models = newList\&lt;Dictionary\&lt;string, string\&gt;\&gt;();

////3. create the bridge between java and cr to get more info N.B. THIS IS IF YOU WANT TO EXTRACT INFO FROM INSILICOCORE

 //3. Process all lines (except the header row!)
foreach (var line in lines.Skip(1))
 {
//3.1 Instantiate the resulting dictionary
var newDict = newDictionary\&lt;string, string\&gt;();

//3.2 Split the data
var cells = line.Split(&#39;\t&#39;);

//3.3 Add an entry for each retrieved header.
for (int i = 0; i \&lt; columnHeaders.Length; i++)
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

## QsarAddinDefinitions

In this class you need to pass all the info of the model. In Vega plugin, you provide all the required info for the QSAR definitions starting from the dictionary filled once you activate one factory.

This class is not mandatory, but it&#39;s useful to have all the definitions in a separate class

The method getMetaDataValues will provide the metadata for the endpoint tree hierarchy.

Code 5 getMetaDataValues mehod that extract info from the dictionary


```cs
 publicstaticDictionary\&lt;string, string\&gt; getMetaDataValues(Dictionary\&lt;string, string\&gt; Modelinfo)
 {
returnnewDictionary\&lt;string, string\&gt;()
 {
 {
&quot;Endpoint&quot;,
Modelinfo[&quot;Endpoint&quot;]
 },
 {
&quot;Effect&quot;,
Modelinfo[&quot;Effect&quot;]
 },TODO IF species is unknown
 {
&quot;Test organisms (species)&quot;,
Modelinfo[&quot;Test organisms (species)&quot;]
 }
 };
 }

```

The method GetM4ObjectAbout will create an object that stores all the info of the model

Code 6 GetM4ObjectAbout method

```cs
publicstaticTbObjectAboutGetM4ObjectAbout(Dictionary\&lt;string, string\&gt; Modelinfo)
 {

returnnewTbObjectAbout(
/\*Description\*/Modelinfo[&quot;Description(long)&quot;],
/\*donator \*/&quot;Istituto di Ricerche Farmacologiche Mario Negri IRCCS Laboratory of Environmental Chemistry and Toxicology Via Mario Negri 2, 20156 Milan, Italy&quot;,
/\* disclaimer\*/&quot;Vega implementation based on version 1.1.5 BETA \nThe application is released under the GNU GPL-3 license\nVega uses the following libraries:\n\tChemistry Development Kit (CDK) ver 1.4.9\n\tiText ver 2.1.4\n\tWeka ver 3.5.8\n\tHttpClient(Apache HttpComponents) ver 4.1.3\n\tjPMML ver 1.3.6&quot;,
/\* authors\*/&quot;Istituto di Ricerche Farmacologiche Mario Negri IRCCS Laboratory of Environmental Chemistry and Toxicology Via Mario Negri 2, 20156 Milan, Italy&quot;,
/\* url \*/&quot;https://www.vegahub.eu/&quot;,
/\* name\*/&quot;VEGA - &quot;+ Modelinfo[&quot;Modelname&quot;],
/\*helpFile\*/System.Reflection.Assembly.GetExecutingAssembly().CodeBase.Replace(&quot;VegaAddins.dll&quot;, &quot;guide/&quot; + Modelinfo[&quot;GuideUrl&quot;]),
/\*additionalInfo \*/
(IEnumerable\&lt;TbObjectAboutTextPair\&gt;)newTbObjectAboutTextPair[2]
 {
newTbObjectAboutTextPair(&quot;Adopted&quot;, &quot;Toolbox 4.4. November 2019&quot;),
newTbObjectAboutTextPair(&quot;Documentation&quot;, System.Reflection.Assembly.GetExecutingAssembly().CodeBase.Replace(&quot;VegaAddins.dll&quot;, &quot;guide/&quot; + Modelinfo[&quot;GuideUrl&quot;]))
 });
 }

```

These info will be displayed in the modules section of the settings (the cog in the upper right corner of toolbox home).

![](RackMultipart20200826-4-wvvtcy_html_e2e8590ec7a3df88.png)

_Figure 5 List of VEGA models present in the ToolBox_

TODO Add screen with the results

## TbQsarddinFactory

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

##

## QsarAddin

The QSARaddin is the class that contains the metods to retrieve prediction, applicability domain, relevancy of qsar and calcualte the possible descriptors.

In vega we populate a dictionary with all the info related to the prediction, and then we use this thicionary to fill the mandatory info specified in predictionAddin.

Code X

```cs
 publicITbPredictionPredict(ITbBasket target)
 {
 target.WorkTask.TbToken.ThrowIfCancellationRequested();

//understand how to pass scalar predictions
TbData predictedTbData = (TbData)Calculate(target);

 //mock descriptor
Dictionary\&lt;string, string\&gt; ModelPred = this.RetrieveModelPreD(target, Modelinfo);

TbDataMockdescriptordata = newTbData(this.qsarUnit, newdouble?());

Dictionary\&lt;string, string\&gt; AdditionalMetadata = newDictionary\&lt;string, string\&gt;()
 {
 {
&quot;Guide name&quot;,

this.Modelinfo[&quot;GuideUrl&quot;]
 } };
if (ModelPred.ContainsKey(&quot;assessment&quot;))
AdditionalMetadata.Add(&quot;Assessment&quot;, ModelPred[&quot;assessment&quot;]);
if (ModelPred.ContainsKey(&quot;assessment\_verbose&quot;))
AdditionalMetadata.Add(&quot;Brief Explanation&quot;, ModelPred[&quot;assessment\_verbose&quot;]);
if (ModelPred.ContainsKey(&quot;Similar\_molecules\_smiles&quot;))
AdditionalMetadata.Add(&quot;Analogues&#39; SMILES&quot;, ModelPred[&quot;Similar\_molecules\_smiles&quot;]);

Dictionary\&lt;TbObjectId, TbData\&gt; matrixdescriptorvalues = newDictionary\&lt;TbObjectId, TbData\&gt;()
 {
 {
this.objectId,
Mockdescriptordata
}
 };
//run method Retrieve ADI, to retrieve all adi indexes
Dictionary\&lt;string, TbData\&gt; ADImetadata = this.RetrieveAdi(target, Modelinfo);
TbMetadata metadata = newTbMetadata((IReadOnlyDictionary\&lt;string, string\&gt;)AdditionalMetadata, (IReadOnlyDictionary\&lt;string, TbData\&gt;)ADImetadata);

returnnewPredictionAddin(predictedTbData, metadata, matrixdescriptorvalues);
 } |
| --- |

There is a method to assess whether the QSAR is relevant for a certain chemical, If not the model will not included in the possible list for the relevant chemicals for that endpoint.

Code x

```cs
 publicboolIsRelevantToChemical(ITbBasket target, outstring reason)
 {

Dictionary\&lt;string, string\&gt; ModelPred = RetrieveModelPreD(target, Modelinfo);
if (ModelPred.ContainsKey(&quot;error&quot;))
 {
 reason = ModelPred[&quot;error&quot;];
returnfalse;
 }
 reason = (string)null;
returntrue;
 } 

```

For Vega implementation, the Applicability domain check is based on Applicability Domain Index. Once retrieved the applicability domain index, all prediction under 0.7 are considered unreliable

Code x

```cs
publicTbDomainStatusCheckDomain(ITbBasket target)
 {
Dictionary\&lt;string, string\&gt; ModelPred = RetrieveModelPreD(target, Modelinfo);

if (ModelPred.ContainsKey(&quot;error&quot;))
 {
returnTbDomainStatus.Undefined;
 }
double ADI;
try
{
 ADI = double.Parse(ModelPred[&quot;ADI&quot;]);
 }
catch
{
returnTbDomainStatus.Undefined;
 }
return ADI \&gt; 0.7 ? TbDomainStatus.InDomain : TbDomainStatus.OutOfDomain;
 }
```

#

# Improvements

## LMC side

Chemicalwithdata object need to be expanded with **more info** (e.g. CAS number) in order to be used in the proper way.

The data table that contains prediction values and metadata has the column names sorted alphabetically. To make easier the consultation of these tables, could be useful to **group the columns in macro areas**.

Some QSAR models are based on values selected according to REACH principles, but related to **more than species**. (For example for fish toxicity studies, the test can be performed on different species as reported on &quot;Chapter R.7b: Endpoint specific guidance&quot;) Toolbox can&#39;t let you to choose more than ones species, or have a possibility to have as species info an identifier for all the approved species for REACH.

Some QSAR models generate a **pdf report** , which contains detailed information about the predictions, reliability and possibly some plots. Currently is not possible to save this pdf after running a model in the TB. This function could be very useful in more than one case.

The API suggest that there is a way to have a personalized applicability **domain explainer** , with custom images, or even an external application. There isn&#39;t yet a clear example on how to add this feature in the plugin.

It&#39;s possible to retrieve train and test information of the developed model. However, the info about these chemical lists is stored into the plugin code. It could be more useful **to gather train and test set from server** , because in this way you could check also the reliability of the training (test) set experimental values compared to the info stored into the toolbox.

## VEGA side

Currently the **scales** are most of the time bound to the model. For classification model each scale, even if it has the same value, is considered as a different entity. For the next verion of the plugin it could be useful to harmonize all the units and scales, in order that different models give comparable results.

It could be useful to have the **pdf report** generated by Vega available for the user. Currently is not possible to download it, once performed the prediction, from the toolbox.

**Training and test** chemicals are not uploaded for all the models. This functionality is available in the standalone version. Is not excluded that this feature will be added in the next versions

For some models is included just a model guide, and not the **QMRF** , that is a template suggested by JRC, that should be used to provide the right documentation for each model. These QMRF will be certainly added in the next versions.