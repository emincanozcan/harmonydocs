# How Do I Parse XML Files Corresponding to manifestUrl in the Huawei CDN Scenario?

You are advised to use [@ifbear/fast-xml-parser](https://ohpm.openharmony.cn/#/en/detail/@ifbear%2Ffast-xml-parser).

Install this package as a dependency.

To use as package dependency $ ohpm install @ifbear/fast-xml-parser

The sample code is as follows:

const { XMLParser, XMLBuilder, XMLValidator} = require("fast-xml-parser");

const parser = new XMLParser();
let jObj = parser.parse(XMLdata);
