

<?xml version="1.0" encoding="utf-8"?>
<resources>

    <!-- Brazil -->
    <ontimcarrier carrier="retbr_retbr"        elabelpath="/system/etc/regulatory/regulatory_info_xt2053-5_br.png" />
    <ontimcarrier carrier="amxbr_clarobr"      elabelpath="/system/etc/regulatory/regulatory_info_xt2053-5_br.png" />
    <ontimcarrier carrier="timbr_timbr"        labelpath=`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"/system/etc/regulatory/regulatory_info_xt2053-5_br.png" />

</resources>


##### https://auth.cern.ch/auth/realms/cern/protocol/openid-connect/auth?client_id=application-portal&redirect_uri=https%3A%2F%2Fapplication-portal.web.cern.ch%2F&state=7aebecd2-57da-41b3-90c6-0575c8c29e06&response_mode=fragment&response_type=id_token%20token&scope=openid&nonce=6fdadf85-7dbf-413d-81d5-fab0d10505e8&code_challenge=zB4FGwkIdDz4BNY9lyFvX18ab0n2N68jZ6E9zNCXxE4&code_challenge_method=S256


diff --git a/fbb.txt b/fbb.txt
new file mode 100644
index 0000000..f4ecdbe
--- /dev/null
+++ b/fbb.txt
@@ -0,0 +1 @@
+adding a new feature
# Reference: #7028.
# Documentation for feature-specific page for security overview at enterprise-level.
versions:
  fpt: '*722960102320066137'
  ghec: '*'
  ghes: '>= 3.7'
  ghae: '>= 3.7'
  

## Hi there 👋

<!--

**Here are some ideas to get you started:**

🙋‍♀️ A short introduction - what is your organization all about?
🌈 Contribution guidelines - how can the community get involved?
👩‍💻 Useful resources - where can the community find your docs? Is there anything else the community should know?
🍿 Fun facts - what does your team eat for breakfast?
🧙 Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
-->

@Edgarruiz8585


### {traducir=traslado}

diff --git a/_posts/2022-02-01-newsletter.md b/_posts/2022-02-01-newsletter.md
new file mode 100644
index 0000000..ee4d308
--- /dev/null
+++ b/_posts/2022-02-01-newsletter.md
@@ -0,0 +1,24 @@
+---
+title: Samsung Internet Newsletter February 2022
+---
+
+This past month we have been....
+
+<!--more-->
+

```
curl -fsO "https://nodejs.org/dist/${VERSION}/SHASUMS256.txt.asc" \
&& gpgv --keyring="/path/to/nodejs-keyring.kbx" --output SHASUMS256.txt < SHASUMS256.txt.asc \
&& shasum --check SHASUMS256.txt
+Enjoy this ghc c2e04040b807a8530e5c83de56bdaaf63a0f183f8fd449bbe6e41f660e647427 *composer.phar
```
:
+
+## [Samsung Internet | Samsung Developers](https://developer.samsung.com/internet)
+
+Insert your descriptive text here...
+* Why is this exciting or relevant?
+* You can use markdown
+
+— Your name: Edgar Manuel Ruiz Arias 
+ -apodo: Edgarruiz8585 
+<figure><img src="https://d3unf4s5rp9dfh.cloudfront.net/SDP/SNS_1280x630.jpg" alt="">
+<figcaption>Demos, articles and documentation to help you make the most of the latest web features in Samsung Internet.</figcaption>
+</figure>
+-https://paypal.me/edgarin8524jj?locale.x=es_XC&country.x=MX
+-https://www.samsung.com/mx/
+<!-- paste posts here -->
diff --git a/assets/css/style.scss b/assets/css/style.scss
index cb83d4d..0ff37fd 100644
--- a/assets/css/style.scss
+++ b/assets/css/style.scss
@@ -7,3 +7,10 @@ figure>img {
 	max-height: 30vh;
 	width: auto;
 }
+
+iframe[seamless]{
+    background-color: transparent;
+    border: 0px none transparent;
+    padding: 0px;
+    overflow: hidden;
+}
diff --git a/index.md b/index.md
index 0fd6bd9..d0bc01d 100644
--- a/index.md
+++ b/index.md
@@ -2,10 +2,9 @@
 title: Samsung Internet Newsletter Archive
 ---
 
-There has been {{site.posts.size}} newsletters made. 
-{% for post in site.posts %}
+<iframe frameborder="0" allowtransparency="true" scrolling="no" seamless="seamless" style="width:100%;" src="https://samsung.us11.list-manage.com/subscribe?u=498f4566539b5e6a3e0505d7d&id=d4fc769788"></iframe>
 
-## [{{ post.title }}]({{ post.url | relative_url }})
+There has been {{site.posts.size}} newsletters made. 
+{% for post in site.posts %}## [{{ post.title }}]({{ post.url | relative_url }})
 {{ post.excerpt }}
-
 {% endfor %}
Reference Manual
Here is a list of all related documentation pages:

Package Alignment/CommonAlignment
Package Alignment/LaserAlignment
Package Alignment/LaserAlignmentSimulation
Package Alignment/LaserDQM
Package Alignment/MillePedeAlignmentAlgorithm
Package Alignment/TrackerAlignment
Package CalibCalorimetry/HcalAlgos
Package CalibCalorimetry/HcalPlugins
Package CalibFormats/HcalObjects
Package CalibFormats/SiStripObjects
Package CalibMuon/DTCalibration
Package CalibTracker/SiPixelConnectivity
Package CondCore/DBCommon
Package CondCore/DBOutputService
Package CondCore/ESSources
Package CondCore/IOVService
Package CondCore/MetaDataService
Package CondCore/Modules
Package CondCore/PluginSystem
Package CondCore/TagCollection
Package CondCore/Utilities
Package CondFormats/HcalObjects
Package CondFormats/SiPixelObjects
Package CondFormats/SiStripObjects
Package Configuration/EventContent
Package Configuration/StandardSequences
Package Configuration/StandardSequences - more details
Package DataFormats/Alignment
Package DataFormats/BTauReco
Package DataFormats/CaloTowers
Package DataFormats/Candidate
Package DataFormats/Common
Package DataFormats/Common: container classes
Package DataFormats/Common: EDM classes
Package DataFormats/Common: helper classes
Package DataFormats/Common: reference classes
Package DataFormats/CSCDigi
Package DataFormats/CSCRecHit
Package DataFormats/DTDigi
Package DataFormats/DTRecHit
Package DataFormats/EgammaCandidates
Package DataFormats/EgammaReco
Package DataFormats/FEDRawData
Package DataFormats/HcalDetId
Package DataFormats/HcalDigi
Package DataFormats/HcalRecHit
Package DataFormats/HepMCCandidate
Package DataFormats/HLTReco
Package DataFormats/JetReco
Package DataFormats/L1GlobalTrigger
Package DataFormats/L1Trigger
Package DataFormats/Math
Package DataFormats/METReco
Package DataFormats/MuonData
Package DataFormats/MuonDetId
Package DataFormats/MuonReco
Package DataFormats/ParticleFlowReco
Package DataFormats/PatCandidates
Package DataFormats/RecoCandidate
Package DataFormats/RPCDigi
Package DataFormats/RPCRecHit
Package DataFormats/SiPixelCluster
Package DataFormats/SiPixelDetId
Package DataFormats/SiStripDetId
Package DataFormats/SiStripDigi
Package DataFormats/TrackerRecHit2D
Package DataFormats/TrackingRecHit
Package DataFormats/TrackReco
Package DataFormats/VertexReco
AOD data tier
Calorimetry Packages
Common Data Formats Packages
Conditions data
Framework and Event Data Model Packages
Geometry
Magnetic Field related Packages
Muon Packages
RAW data tier
RAW Data Format Packages
RECO data tier
Reconstruction Packages
RECO and AOD Data Format Packages
The Reference Manual
Building and configuring the Reference Manual
Common services
SIM data tier
SIM Data Format Packages
Simulation Packages
Tracker Packages
Analysis Tools Release Notes - CMSSW_2_1_x
Calibration and Alignment Release Notes - CMSSW_2_1_x
DQM Release Notes - CMSSW_2_1_x
Fast Simulation Release Notes - CMSSW_2_1_x
Framework Release Notes - CMSSW_2_1_X
HLT Release Notes - CMSSW_2_1_x
L1 Software Release Notes - CMSSW_2_1_x
Reconstruction Release Notes - CMSSW_2_1_x
Package Documentation/ReleaseNotes
Release Notes for CMSSW_2_1_x
Simulation Release Notes - CMSSW_2_1_x
Visualization Release Notes - CMSSW_2_1_x
Package DQM/EcalBarrelMonitorClient
Package DQM/EcalBarrelMonitorDbModule
Package DQM/EcalBarrelMonitorModule
Package DQM/EcalBarrelMonitorTasks
Package DQM/EcalCommon
Package DQM/EcalEndcapMonitorClient
Package DQM/EcalEndcapMonitorDbModule
Package DQM/EcalEndcapMonitorModule
Package DQM/EcalEndcapMonitorTasks
Package DQM/HcalMonitorClient
Package DQM/HcalMonitorModule
Package DQM/HcalMonitorTasks
Package DQM/SiPixelMonitorDigi
Package DQM/SiPixelMonitorRawData
Package Validation/TrackerRecHits
Package DQM/SiStripCommissioningSources
Package DQM/SiStripCommon
Package EventFilter/AutoBU
Package EventFilter/CastorRawToDigi
Package EventFilter/CSCRawToDigi
Package EventFilter/DTRawToDigi
Package EventFilter/DTTFRawToDigi
Package EventFilter/HcalRawToDigi
Package EventFilter/L1GlobalTriggerRawToDigi
Package EventFilter/Modules
Package EventFilter/Processor
Package EventFilter/ResourceBroker
Package EventFilter/ShmBuffer
Package EventFilter/ShmReader
Package EventFilter/SiPixelRawToDigi
Package EventFilter/SiStripRawToDigi
Package EventFilter/StorageManager
Package EventFilter/Utilities
Package FastSimulation/PileUpProducer
Package FWCore/Framework
Package FWCore/FWLite
Package FWCore/Integration
Package FWCore/MessageLogger
Package FWCore/MessageService
Package FWCore/Modules
Package FWCore/ParameterSet
Package FWCore/Python
Package FWCore/ServiceRegistry
Package FWCore/Services
Package FWCore/Skeletons
Package FWCore/Utilities
Package Geometry/CaloGeometry
Package Geometry/CaloTopology
Package Geometry/CommonDetUnit
Package Geometry/CommonTopologies
Package Geometry/DTGeometry
Package Geometry/DTGeometryBuilder
Package Geometry/GlobalTrackingGeometryBuilder
Package Geometry/MuonNumbering
Package Geometry/TrackerCommonData
Package Geometry/TrackerGeometryBuilder
Package Geometry/TrackerNumberingBuilder
Package HLTrigger/Configuration
Package IORawData/DTCommissioning
Package IORawData/HcalTBInputService
Package L1Trigger/CSCTriggerPrimitives
Package L1Trigger/DTBti
Package L1Trigger/DTSectorCollector
Package L1Trigger/DTTrackFinder
Package L1Trigger/DTTraco
Package L1Trigger/DTTrigger
Package L1Trigger/DTTriggerServerPhi
Package L1Trigger/DTTriggerServerTheta
Package L1Trigger/DTUtilities
Package L1Trigger/GlobalCaloTrigger
Package L1Trigger/GlobalMuonTrigger
Package L1Trigger/GlobalTrigger
Package L1Trigger/GlobalTriggerAnalyzer
Package L1Trigger/L1ExtraFromDigis
Package L1TriggerOffline/L1ExtraTestAnalyzer
Package L1Trigger/TextToDigi
Package L1TriggerConfig/DTTrackFinder
Package L1TriggerConfig/L1GeometryProducers
Package L1TriggerConfig/L1ScalesProducers
Package MagneticField/Engine
Package MagneticField/UniformEngine
Package MagneticField/VolumeBasedEngine
Package OnlineDB/SiStripConfigDb
Package OnlineDB/SiStripESSources
Package PerfTools/Callgrind
Package PerfTools/EdmEvent
Package PhysicsTools/CandUtils
Physics Analysis Tools Packages
Package PhysicsTools/HepMCCandAlgos
Package PhysicsTools/JetMCAlgos
Package PhysicsTools/JetMCUtils
Package PhysicsTools/CandExample
Package PhysicsTools/PythonAnalysis
Package PhysicsTools/RecoAlgos
Package PhysicsTools/UtilAlgos
Package PhysicsTools/Utilities
Package RecoBTag/BTagTools
Package RecoBTag/Configuration
Package RecoBTag/SoftLepton
Package RecoBTag/TrackProbability
Package RecoEcal/EgammaCoreTools
Package RecoJets/JetAlgorithms
Package RecoJets/JetAnalyzers
Package RecoLocalCalo/CaloTowersCreator
Package RecoLocalCalo/Configuration/ecalLocalReco
Package RecoLocalCalo/HcalRecAlgos
Package RecoLocalCalo/HcalRecProducers
Package RecoLocalMuon/Configuration
Package RecoLocalMuon/CSCSegment
Package RecoLocalMuon/DTRecHit
Package RecoLocalMuon/DTSegment
Package RecoLocalTracker/ClusterParameterEstimator
Package RecoLocalTracker/Configuration
Package RecoLocalTracker/SiPixelClusterizer
Package RecoLocalTracker/SiPixelRecHits
Package RecoLocalTracker/SiStripRecHitConverter
Package RecoLocalTracker/SiStripZeroSuppression
Package RecoMuon/Configuration
Package RecoMuon/CosmicMuonProducer
Package RecoMuon/GlobalMuonProducer
Package RecoMuon/GlobalTrackFinder
Package RecoMuon/L2MuonIsolationProducer
Package RecoMuon/L3MuonIsolationProducer
Package RecoMuon/L3MuonProducer
Package RecoMuon/MuonIsolation
Package RecoMuon/MuonIsolationProducers
Package RecoMuon/TrackerSeedGenerator
Package RecoParticleFlow/PFClusterProducer
Package RecoParticleFlow/PFClusterTools
Package RecoParticleFlow/PFProducer
Package RecoParticleFlow/PFRootEvent
Package RecoTBCalo/HcalTBObjectUnpacker/
Package RecoTBCalo/HcalTBTools
Package RecoTracker/TkHitPairs
Package RecoTracker/TkMSParametrization
Package RecoTracker/TkSeedGenerator
Package RecoTracker/TkTrackingRegions
Package RecoTracker/TrackProducer
Package RecoVertex/TertiaryTracksVertexFinder
Package SUBSYSTEM/PACKAGE
Package SimCalorimetry/EcalElectronicsEmulation
Package SimCalorimetry/EcalSimAlgos
Package SimCalorimetry/EcalSimProducers
Package SimCalorimetry/EcalZeroSuppressionAlgos
Package SimCalorimetry/EcalZeroSuppressionProducers
Package SimDataFormats/CaloHit
Package SimDataFormats/TrackerDigiSimLink
Package SimDataFormats/TrackingAnalysis
Package SimG4CMS/EcalTestBeam
Package SimG4CMS/Tracker
Package SimGeneral/HepPDTESSource
Package SimGeneral/HepPDTRecord
Package SimGeneral/TrackingAnalysis
Package SimMuon/CSCDigitizer
Package SimTracker/Common
Package SimTracker/Records
Package SimTracker/SiPixelDigitizer
Package SimTracker/SiStripDigitizer
Package SimTracker/TrackAssociation
Package SimTracker/TrackAssociatorESProducer
Package SimTracker/TrackerHitAssociation
Package SimTracker/VertexAssociation
Package TBDataFormats/HcalTBObjects
Package TrackingTools/KalmanUpdators
Package TrackingTools/MaterialEffects
Package TrackingTools/TrackFitters
Package TrackPropagation/SteppingHelixPropagator
Package Validation/EcalClusters
Package Validation/EcalDigis
Package Validation/GlobalDigis
Package Validation/GlobalHits
Package Validation/GlobalRecHits
Package Validation/RecoEgamma
Package Validation/RecoTrack
Package Validation/TrackerDigis

##### https://cms-ecaldaq-doxygen.web.cern.ch/cms-ecaldaq-doxygen/
