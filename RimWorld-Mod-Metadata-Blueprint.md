# RimWorld Mods MetaData Blueprint (proposed)

**Purpose:** To provide a single format for Metadata that a mod author may provide so that 3rd party programs (as well RimWorld if they are so inclined) can use to get additional information about a mod. By having a single format it is hoped that going forward we have a single file that will contain all extended information about a mod.

**Language:** XML

**File:** mod/About/About.xml

Please note all attributes are located under the ModMetaData heading. It may be clearer by looking at the example syntax below

**Current attributes included in RimWorld release (A9 as of writing)**

|Attribute|Explanation|
|---------|-----------|
|name     |Mod Name   |
|author   |Author Name|
|url      |URL for Mod Homepage|
|targetVersion|Target RimWorld Version|
|description|Brief Description of the Mod|

**Proposed new attributes**

|Attribute |Explanation|Comments|Can be Specified multiple times|
|----------|-----------|--------|-------------------------------|
|modVersion|Current version of the Mod|||
|knownIncompatability/modName|name of known mod incompatibility|This would be used to declare a mod as incompatible with this mod.|X|
|knownIncompatability/compatabilityMod|name of additional mod that would make the incompatible mod compatible|This could be an additional mod that would only be loaded if both this mod and the incompatible mod were loaded there would in turn make them compatible|X|
|loadBefore|mod name that this mod must be loaded before|If this mod needs to be loaded before another mod, you would put that mod name here|X|
|loadAfter|mod name that this mod must be loaded after|If this mod needs to be loaded after another mod, you would put that mod name here|X|
|recommendedMod|mod name that is recommended to be loaded with this mod|An additional mod that is recommended to be used with this mod|X|
|images|mod images container|||
|images/logo|mod logo|||
|images/screenshot|mod screenshots||X|

**Example About.xml**
```XML
<ModMetaData>
  <name>My Awesome Mod</name>
  <author>bvierra</name>
  <url>https://github.com/bvierra/testmod</url>
  <targetVersion>A9</targetVersion>
  <description>This is My Awesome Mod! You will love it!</description>
  <modVersion>0.1.0</modVersion>
  <knownIncompatability>
    <modName>A Bad Mod</modName>
    <compatabilityMod>Awesome Mod+Bad Mod</compatabilityMod>
  </knownIncompatability>
  <knownIncompatability>
    <modName>A Really Bad Mod</modName>
  </knownIncompatability>
  <loadBefore>My Awesome Mod extra GFX</loadBefore>
  <recommendedMod>My Awesome Mod extra GFX</recommendedMod>
</ModMetaData>
```