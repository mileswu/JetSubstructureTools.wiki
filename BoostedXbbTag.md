<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Xbb Tagging v1.0](#xbb-tagging-v10)
  - [Using in RootCore package (EL::Algorithm)](#using-in-rootcore-package-elalgorithm)
    - [Overriding the jet used](#overriding-the-jet-used)
  - [Initializing the Tool](#initializing-the-tool)
    - [Tool Return Values](#tool-return-values)
    - [Tagger Algorithm](#tagger-algorithm)
    - [Recommendations File](#recommendations-file)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Xbb Tagging v1.0

For use on xAOD jets (+muons)!

- This uses the [muon selector tool](https://twiki.cern.ch/twiki/bin/view/Atlas/MuonSelectionTool) to select the correct [muon quality](https://twiki.cern.ch/twiki/bin/view/Atlas/XAODMuon#How_to_retrieve_muon_quality_inf) 

## Using in RootCore package (EL::Algorithm)

`cmt/Makefile.RootCore` include:
```
PACKAGE_DEP      =   ... JetSubStructureUtils ...
```

Header include:
```c++
#include "JetSubStructureUtils/BoostedXbbTag.h"
```

Add a private member variable to your eventloop algorithm's header
```c++
JetSubStructureUtils::BoostedXbbTag* m_higgsTagger = nullptr;
```

Inside the `initialize()` call:
```c++
// load up the Xbb tagger
std::string wk_pt("medium");
std::string recs_file("$ROOTCOREBIN/data/JetSubStructureUtils/config_13TeV_20150710_Htagging.dat");
std::string boson_type("Higgs");
std::string alg_name("AK10LCTRIMF5R20");
int num_bTags(2);
bool debug(false);
bool verbose(false);
m_higgsTagger = new JetSubStructureUtils::BoostedXbbTag(wk_pt, recs_file, boson_type, alg_name, num_bTags, debug, verbose);
```

Inside `execute()` call:
```c++
const xAOD::MuonContainer* muons = ...;
const xAOD::JetContainer* jets = ...;
for(auto jet: *jets)
  bool isHiggsTagged = m_higgsTagger.result(*jet, muons);
```

Inside `finalize()` call:
```c++
if(m_higgsTagger) delete m_higgsTagger;
```

### Overriding the jet used

If your jet doesn't have any of the appropriate decorations for whatever reason, you can override the automatic lookup and retrieval by using the overloaded `result()` function:
```c++
const xAOD::MuonContainer* muons = ...;
const xAOD::JetContainer* jets = ...;
for(auto jet: *jets)
  bool isHiggsTagged = m_higgsTagger.result(*jet, "AK10LCTRIMF5R20", muons);
```

The string for the second argument must match one of the columns in the provided configuration file.

## Initializing the Tool

The constructor takes 6 different arguments. The defaults are bolded where appropriate.

variable | description | values
---------|-------------|--------
working point | see a recommendations file for the working points available | veryloose, loose, **medium**, tight
recommendations file | path to the recommendations file | ...
boson type | which kind of boson to tag | Higgs
algorithm name | which algorithm to use for the jet | AK10LCTRIMF5R20
bTag multiplicity | min num of required bTags | 2
debug | enable debug output in case there are errors when trying to track down why you have more false tags | true, **false**
verbose | significant verbosity to understand what the hell the tagger is doing | true, **false**

### Tool Return Values

The tagging tool returns many different values. Negative values (less than zero) correspond to a problem with the jet or the muons. Nonneggative (0, 1) correspond to the tagger working but either not tagged (0) or tagged (1). If you run into a problem, you might want to flip on `m_debug` or `m_verbose` to see the specific issue

 value | meaning
-------|--------
  1    | Jet is tagged
  0    | Jet is not tagged
  -1   | Jet doesn't pass kinematic cuts
  -2   | A problem with the track jets
  -3   | A problem with the muons
  -9   | A generic problem (tool configuration, missing values or variables)

### Tagger Algorithm

The main algorithm is quite involved and will be described more fully in depth here later. Read the code to see what goes on. In particular, the steps taken are

1. Apply kinematic cuts to the jet
2. Get all AntiKt2TrackJets asssociated with the jet
  - Clean the track jets using the kinematic selections
3. B-tag the two leading track-jets
4. If both track-jets are b-tagged, match the muon (if any) to these b-tagged track-jets
  - only use muons that have passed kinematic selections
  - if more than 1 muon matches a track jet (within the radius of the track jet), only use the muon closest in DR
5. Correct the fat-jet mass by putting the matched muon back
  - also correct for double-counting using the energy loss calculation
6. Set a cut on the corrected fat jet mass
7. Cut on the D2 of the fat-jet (D2 from calorimeter constituents only)

### Recommendations File

One recommendation file is provided for HiggsTagging. Look in [JetSubStructueUtils/data](https://github.com/mileswu/JetSubstructureTools/tree/master/JetSubStructureUtils/data) to see it.
