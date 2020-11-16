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
Dictionary<string, string> ModelPred = this.RetrieveModelPreD(target, Modelinfo);

TbDataMockdescriptordata = newTbData(this.qsarUnit, newdouble?());

Dictionary<string, string> AdditionalMetadata = newDictionary<string, string>()
 {
 {
"Guide name",

this.Modelinfo["GuideUrl"]
 } };
if (ModelPred.ContainsKey("assessment"))
AdditionalMetadata.Add("Assessment", ModelPred["assessment"]);
if (ModelPred.ContainsKey("assessment\_verbose"))
AdditionalMetadata.Add("Brief Explanation", ModelPred["assessment\_verbose"]);
if (ModelPred.ContainsKey("Similar\_molecules\_smiles"))
AdditionalMetadata.Add("Analogues&#39; SMILES", ModelPred["Similar\_molecules\_smiles"]);

Dictionary<TbObjectId, TbData> matrixdescriptorvalues = newDictionary<TbObjectId, TbData>()
 {
 {
this.objectId,
Mockdescriptordata
}
 };
//run method Retrieve ADI, to retrieve all adi indexes
Dictionary<string, TbData> ADImetadata = this.RetrieveAdi(target, Modelinfo);
TbMetadata metadata = newTbMetadata((IReadOnlyDictionary<string, string>)AdditionalMetadata, (IReadOnlyDictionary<string, TbData>)ADImetadata);

returnnewPredictionAddin(predictedTbData, metadata, matrixdescriptorvalues);
 } |
| --- |

There is a method to assess whether the QSAR is relevant for a certain chemical, If not the model will not included in the possible list for the relevant chemicals for that endpoint.

Code x

```cs
 publicboolIsRelevantToChemical(ITbBasket target, outstring reason)
 {

Dictionary<string, string> ModelPred = RetrieveModelPreD(target, Modelinfo);
if (ModelPred.ContainsKey("error"))
 {
 reason = ModelPred["error"];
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
Dictionary<string, string> ModelPred = RetrieveModelPreD(target, Modelinfo);

if (ModelPred.ContainsKey("error"))
 {
returnTbDomainStatus.Undefined;
 }
double ADI;
try
{
 ADI = double.Parse(ModelPred["ADI"]);
 }
catch
{
returnTbDomainStatus.Undefined;
 }
return ADI > 0.7 ? TbDomainStatus.InDomain : TbDomainStatus.OutOfDomain;
 }
```
