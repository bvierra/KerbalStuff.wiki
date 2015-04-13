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

|Attribute |Explanation|Comments|
|----------|-----------|--------|
|modVersion|Current version of the Mod||
|knownIncompatability|name of known mod incompatibility|This would be used to declare a mod as incompatible with this mod|
|knownIncompatability/compatabilityMod|name of additional mod that would make the incompatible mod compatible|

