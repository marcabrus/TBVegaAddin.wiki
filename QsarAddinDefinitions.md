In this class you need to pass all the info of the model. In Vega plugin, you provide all the required info for the QSAR definitions starting from the dictionary filled once you activate one factory.

This class is not mandatory, but it&#39;s useful to have all the definitions in a separate class

The method getMetaDataValues will provide the metadata for the endpoint tree hierarchy.

Code 5 getMetaDataValues mehod that extract info from the dictionary


```cs
 publicstaticDictionary<string, string> getMetaDataValues(Dictionary<string, string> Modelinfo)
 {
returnnewDictionary<string, string>()
 {
 {
"Endpoint",
Modelinfo["Endpoint"]
 },
 {
"Effect",
Modelinfo["Effect"]
 },TODO IF species is unknown
 {
"Test organisms (species)",
Modelinfo["Test organisms (species)"]
 }
 };
 }

```

The method GetM4ObjectAbout will create an object that stores all the info of the model

Code 6 GetM4ObjectAbout method

```cs
publicstaticTbObjectAboutGetM4ObjectAbout(Dictionary<string, string> Modelinfo)
 {

returnnewTbObjectAbout(
/\*Description\*/Modelinfo["Description(long)"],
/\*donator \*/"Istituto di Ricerche Farmacologiche Mario Negri IRCCS Laboratory of Environmental Chemistry and Toxicology Via Mario Negri 2, 20156 Milan, Italy",
/\* disclaimer\*/"Vega implementation based on version 1.1.5 BETA \nThe application is released under the GNU GPL-3 license\nVega uses the following libraries:\n\tChemistry Development Kit (CDK) ver 1.4.9\n\tiText ver 2.1.4\n\tWeka ver 3.5.8\n\tHttpClient(Apache HttpComponents) ver 4.1.3\n\tjPMML ver 1.3.6",
/\* authors\*/"Istituto di Ricerche Farmacologiche Mario Negri IRCCS Laboratory of Environmental Chemistry and Toxicology Via Mario Negri 2, 20156 Milan, Italy",
/\* url \*/"https://www.vegahub.eu/",
/\* name\*/"VEGA - "+ Modelinfo["Modelname"],
/\*helpFile\*/System.Reflection.Assembly.GetExecutingAssembly().CodeBase.Replace("VegaAddins.dll", "guide/" + Modelinfo["GuideUrl"]),
/\*additionalInfo \*/
(IEnumerable<TbObjectAboutTextPair>)newTbObjectAboutTextPair[2]
 {
newTbObjectAboutTextPair("Adopted", "Toolbox 4.4. November 2019"),
newTbObjectAboutTextPair("Documentation", System.Reflection.Assembly.GetExecutingAssembly().CodeBase.Replace("VegaAddins.dll", "guide/" + Modelinfo["GuideUrl"]))
 });
 }

```

These info will be displayed in the modules section of the settings (the cog in the upper right corner of toolbox home).

![](RackMultipart20200826-4-wvvtcy_html_e2e8590ec7a3df88.png)

_Figure 5 List of VEGA models present in the ToolBox_

TODO Add screen with the results