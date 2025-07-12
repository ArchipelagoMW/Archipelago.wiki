Sometimes we remove parts of release notes for brevity / user relevance. Here is where the unabridged versions of these release notes are posted.

# 0.6.2

## New Games

* Jak and Daxter: The Precursor Legacy [@massimilianodelliubaldini] #3291 #5031 #5152
* shapez [@BlastSlimey] #3960 #5034 #5086 #5047
* Super Mario Land 2 [@Alchav] #2730

## Removed Games

* Zork Grand Inquisitor [@nbrochu] #4884
* Rogue Legacy [@ThePhar] #5177
* Clique [@ThePhar] #5177 [@NewSoupVi] #5181
* Minecraft [@KonoTyran] #4672 [@Exempt-Medic] #5118
* Slay the Spire [@KonoTyran] #4673

## Archipelago

### Core (Major changes)

* Add spoiler-only output mode [@Zannick] #4059
* Support default value with cache_self1 [@Jouramie] #4667
* Add Region.add_event [@NewSoupVi] #2965
* Add "OptionCounter", use it for generic "StartInventory" and Witness "TrapWeights" [@NewSoupVi] #3756
* Add an is_event property to Item to match the one on Location [@alwaysintreble] #3401
* Institute limit of 10000 items on StartInventory [@NewSoupVi] #4972
* Add state add/remove helpers [@alwaysintreble] #4845
* Make get_all_state pre_fill and sweeping optional [@alwaysintreble] #4828
* Hard-deprecate old options API (by August 10th 2024) [@NewSoupVi] #3284
* KivyMD and Launcher overhaul [@Silvris] #3934 #4876 #4815 #4903 #3470 [@alwaysintreble] #3470 #4930 [@EmilyV99] #4842 [@Ziktofel] #4827
* Plando Items "rewrite" [@Silvris] #3046 [@Exempt-Medic] #5101 #5040 #5099 #5112 

### Core

* Generation speed improvements [@Mysteryem] #4583 #4535 #4274 #4536 #4990
* Various documentation, logging / error messages, typing [@NewSoupVi] #3388 [@qwint] #4927 #5089 [@Berserker66] #4751 [@nicholassaylor] #4986
* Make accessibility_corrections only state.remove if the location was collected [@qwint] #4693
* Handle integer arguments in player names gracefully [@CodeTriangle] #4151
* Prevent worlds from using LogicMixin incorrectly (having class variables without an init_mixin) [@NewSoupVi] #3974
* Made want_reply follow the specs in the docs [@Ishigh1] #4750
* Require clients to support overlapping IDs [@Berserker66] #4451 #4896
* No longer log ID ranges on generate [@Berserker66] #4013
* Always embed Archipelago [@Berserker66] #4880
* Update certifi [@Berserker66] #4954
* Make Perfect Fuzzy Match Prioritize Casing [@Exempt-Medic] #4956
* Use the location of `Utils.py` rather than `main` to determine the AP Folder [@silasary] #4009
* Prepare worlds.Files for APWorldContainer [@Berserker66] #4331
* Disable worlds_disabled [@Berserker66] #5014
* Reconfigure stdout to utf8 [@silasary] #5017
* Generate templates faster and "cleaner" [@Berserker66] #5019
* Don't reconfigure stdout if it's fake [@black-sliver] #5020
* Fix a playthrough crash when a world uses "placement based logic" [@NewSoupVi] #3915
* Add descriptions to components [@FlitPix] #4849
* Don't attempt to write to the inside of an OSX App Bundle [@silasary] #4380
* Ensure slot_data and er_hint_info are only base data types [@Berserker66] #5144
* Clients: Stop updating datapackage in persistent_storage [@black-sliver] #4799
* Core & Various Worlds: Define patch_file_ending to APPlayerContainer [@qwint] #5058
* Generate: Don't force player name for weights files [@alwaysintreble] #4943
* Options: Cleanup CommonOptions.as_dict [@alwaysintreble] #4921
* Setup: Use sha256 for timestamp server [@Berserker66] #4892
* Setup: Offer the default-on option to clean /lib folder on update [@Berserker66] #4890
* Linux/AppImage: avoid adding cwd to LD_LIBRARY_PATH [@black-sliver] #5029

### MultiServer

* Extend datastore "update" operation to work on lists as well, acting as a pseudo "set union". [@NewSoupVi] #4666
* Another Hint Priority + Item Links bug oh boy [@NewSoupVi] #4874
* Import get_settings from the correct module [@black-sliver] #4914
* More guardrails for nolocation clients [@qwint] #4470

### WebHost

* Standardize some 404 redirects [@massimilianodelliubaldini] #4642
* Update cert file daily in customserver.py [@Berserker66] #4454
* Custom proc title for Generator and MultiHoster [@black-sliver] #4310
* Remove styleController.js and replace functionality with HTML/CSS. [@ThePhar] #4852
* Use JS to refresh waitSeed if scripting is enabled [@Berserker66] #4843
* Fix Sphere Tracker crashing on item links [@qwint] #4855
* Add link to new session page [@qwint] #4857
* Fix get_seeds api endpoint [@qwint] #4889
* Allow APPlayerContainers from "custom" worlds to be displayed in rooms [@Silvris] #4981
* Update Flask to 3.1.1 [@black-sliver] #5052
* Use expected APPlayerContainer manifest location directly when ingesting them [@qwint] #4754
* Add blurb about patch files to the host page [@palex00] #4974

### CI

* Ignore F824 [@black-sliver] #4790
* Update action ubuntu build runners to 22.04 [@black-sliver] #4847
* Add optional windows release build and build attestation [@black-sliver] #4940
* Add GH_REPO environment variable to labeler [@BadMagic100] #5081

### Tests

* Fix world unittests with unittest module [@Silvris] #4895
* Don't use `type` as `Callable` [@beauxq] #4866
* Test that a world can generate with item links [@alwaysintreble] #2081
* Make overlapping test actually print out the overlaps [@Jarno458] #4431
* Actually run tests in `init.py` files [@Ixrec] #4969
* Create CollectionState after MultiWorld.worlds [@qwint] #4949

### Docs

* Include that DeathLink cause can be an empty string [@Exempt-Medic] #4729
* Remove false claim that rules can be set in generate_basic [@Exempt-Medic] #4809
* Add FAQ section for corrupted metadata debugging [@qwint] #4705
* Fix parse_yaml in adding games.md [@black-sliver] #4872
* Update comment for create_item in world api.md [@ScipioWright] #4919
* Direct mac users to Launcher.py [@Bicoloursnake] #4767
* Minor wording changes in apworld_dev_faq.md [@ScipioWright] #4947
* Update line length in apworld faq doc [@qwint] #4960
* Add a "soft logic" question to apworld_dev_faq.md [@Ixrec] #4953
* Add a "missable locations" question to apworld_dev_faq.md [@Ixrec] #4965
* Update Snippets to Modern Type Hints [@nicholassaylor] #4987
* Rework the "Events" section of world api.md [@Ixrec] #5012
* Make plando guide more user friendly [@massimilianodelliubaldini] #4858
* Fix link for origin_region_name in world_api.md [@ScipioWright] #5149
* Fix 'get_pre_fill_items' being typo'd as 'get_prefill_items' [@Ixrec] #5167
* Tests: Add naming / file naming conventions [@black-sliver] #4982
* Additional detail and organization to adding games.md [@massimilianodelliubaldini] #4805
* Update to adding games.md based on kivymd [@massimilianodelliubaldini] #4816
* Update tests.md to clarify that ModuleUpdate.py is a prerequisite for running tests [@Emerassi] #4970

### CommonClient

* Rip out old global name lookup [@Berserker66] #4941
* Remove Datapackage Version handling [@qwint] #4487
* Add docs for attributes [@qwint] #5003
* Fix extra panels added to `main_area_container` [@beauxq] #5151

### BizHawkClient

* Fix script to list all cores instead of explicit mapping [@Zunawe] #5033

### Generic Entrance Randomizer

* Only consider usable exits when calculating dead-ends [@Ars-Ignis] #4701

### Launcher

* Add search box [@massimilianodelliubaldini] #4863
* Update header docstring [@qwint] #4777
* Warn if there is no file browser [@Zannick] #4275
* Fix on file drop error message [@qwint] #5026
* Skip launcher gui when opening webhost list with no game handlers [@qwint] #4888
* Fix Cli Components when installed to a directory with a space [@qwint] #5091
* Launcher/Utils: reset LD_LIBRARY_PATH for system EXEs [@black-sliver] #5022

### Various Worlds

* Replace utils.get_settings [@JusticePS] #5043 [@threeandthreee] #4818 [@josephwhite] #4957 [@black-sliver] #4821
* Updated various game pages and setup guides: BRC [@TRPG0] #4861; CF [@SunCatMC] #4893 #4973; OOT [@ScootyPuffJr1] #5041; SoE [@black-sliver] #5064



## Game Updates

### Adventure

* Set Victory Condition Earlier [@Exempt-Medic] #4810
* Update AdventureDeltaPatch.read_contents to return the manifest as required by #4331 [@NewSoupVi] #5016

### A Hat in Time

* Add start_inventory_from_pool and get_filler_item_name [@CookieCat45] #4798
* Fix client argument handling [@duckboycool] #4992
* Add Dweller Mask requirement to normal logic Rush Hour [@Mysteryem] #4499

### A Link to the Past

* Add keydrop locations to location groups [@ScootyPuffJr1] #4465
* Rip Lttp specific entrance code out of core and use Region helpers [@alwaysintreble] #1960
* Update to options API [@nicholassaylor] #4134
* Fix generation if other games are involved [@Berserker66] #4901
* Increase gen rate of pedestal goal with limited rupee pool [@Berserker66] #4905
* Make progression health optional [@Berserker66] #4918
* Swamp Palace West logic fix [@Alchav] #4936
* Fix take_any leaving a placed item in the multiworld itempool [@NewSoupVi] #5108
* Use .name when appropriate in subtests [@qwint] #5107

### Aquaria

* Fixing open waters urns not breakable with nature forms logic bug [@tioui] #5072

### Castlevania - Circle of the Moon

* Fixed DeathLinks sent by a different instance of the same slot not being received. [@LiquidCat64] #4726
* Added Nerf Roc Wing to Slot Data so the most recent PopTracker can autotrack the option. 
* Max Ups for the Harmony of Dissonance apworld now show as Max Ups in CotM [@LiquidCat64] #5051
* Fixed the Advance Collection ROM not working at all [@LiquidCat64] #5132

### Civilization VI

* Update setup documentation to account for common pitfalls [@hesto2] #4797
* Remove erroneous boost prereqs for computers boost [@hesto2] #5134
* Updated setup and info pages [@DJ-lennart] #5123

### Castlevania 64

* Fixed DeathLinks sent by a different instance of the same slot not being received. [@LiquidCat64] #4727
* Sent DeathLink messages now include the name of the area the death occurred in.
* If Increase Shimmy Speed is enabled, holding Z will now allow the regular speed. [@LiquidCat64] #4730

### Donkey Kong Country 3

* Add missing indirect conditions [@Mysteryem] #5073

### DLC Quest

* Skip two long tests in the main pipeline [@agilbert1412] #4862
* Add missing indirect conditions [@Mysteryem] #5074
* Bug Fix more item then location non existing start inventory [@axe-y] #4735
* Bug Fix Start inventory lfod [@axe-y] #5176

### Dark Souls 3

* Mark a lizard location that was previously not annotated [@nex3] #4860
* Fixes "US: Homeward Bone - foot, drop overlook" location [@TVV1GK] #4875
* Fix the name of "Red and White Round Shield" [@nex3] #4994
* Don't make unrandomized items into events [@nex3] #5018
* Fix Non-Crow Itemlinking and Mark Aldrich Ruby and Twin Dragon Greatshield As Missable [@Exempt-Medic] #4510
* Apply Rules to Non-Randomized Locations [@Exempt-Medic] #5106
* Link to the appropriate .NET runtime for Proton [@nex3] #5093

### Factorio

* Fix FloatRanges writing effectively nil into the mod [@Berserker66] #4846
* Remove FactorioClient executable [@Berserker66] #4928
* Implement custom filler items [@Berserker66] #4945
* Client cleanup and prevent process bomb [@Berserker66] #4882
* Revamp args parsing and passing [@Berserker66] #5036
* Fix link to world_gen documentation [@remyjette] #5171

### Final Fantasy

* Bizhawk Client and APWorld Support [@Rosalie-A] #4448

### Hollow Knight

* Workaround webhost bug with namedrange defaults out of range [@qwint] #4819
* Fix docs whitespace [@qwint] #4885

### Kingdom Hearts 2

* Give warning when client has cached locations [@JaredWeakStrike] #5000
* Raise exception for misusing DonaldGoofyStatsanity option [@JaredWeakStrike] #4710
* Update Docs [@shananas] #4869 [@Omnises] #4871

### Link’s Awakening DX

* More tracker support [@threeandthreee] #4355
* Remove Copyrighted Assets [@threeandthreee] #4935
* Improve fake tracker items [@kbranch] #4897
* Fix force_start_item sometimes placing a different copy of the item than it is removing from the itempool [@NewSoupVi] #5110
* Update Marin Joke Text [@Exempt-Medic] #5178

### Lingo

* Minor improvements and bug fixes [@hatkirby] #4822 #4825 #5005

### Lufia II Ancient Cave

* Rearrange tests to comply with new conventions [@el-u] #5001

### Mario & Luigi Superstar Saga

* Fix generation error with emblem hunt and no digspots [@Mysteryem] #4859

### Mega Man 2

* Fix invalid weakness failsafe and refactor weakness tests [@Silvris] #4899

### MegaMan Battle Network 3
* Adds beach access to "Help with Rehab" job bonus reward check [@digiholic] #4963
* Fixes to some intermittent generation errors and some general UX smoothing [@digiholic] #5077

### Muse Dash

* Update to Otaku Pack Vol 20 [@DeamonHunter] #4924
* Update to Rotaeno Update/7th Anniversary [@DeamonHunter] #5066

### Noita

* Modernization Refactor [@ScipioWright] #4980

### Overcooked! 2

* Account for Multi-classification Items in Progression Balancing [@Exempt-Medic] #4929

### Old School Runescape

* New Tasks, New Options, Compatibility with new Plugin Features [@digiholic] #4688

### Pokemon Red and Blue

* Client: Send bounce messages with current map ID in preparation for tracker map-tabbing [@gerbiljames] #5121
* Fix PC Item [@Alchav] #4835
* Convert to Procedure Patch [@Zunawe] #4801
* Link to New Tracker [@palex00] #5122

### Raft

* Small Docs Update, Fix Advanced Scarecrow [@SunnyBat] #5008
* Implement get_filler_item_name and refactor filler item code a bit [@NewSoupVi] #4782

### Sonic Adventure 2 Battle

* Logic Fixes [@PoryGone] #5009 #5095

### Saving Princess

* Fix use of Subprocess Helpers [@qwint] #5103

### Shivers

* Fix get_pre_fill_items [@Exempt-Medic] #5113

### Super Metroid

* Fix FakeROM instances sharing the same data dictionary [@Mysteryem] #4912

### SMZ3

* Replace Copyrighted Credits Music [@lordlou] #4978

### Super Mario World

* V2.1 Feature Update [@PoryGone] #4652

### Stardew Valley

* Added Trap Distribution Option [@agilbert1412] #4601
* Switched to Generic Entrance Randomizer [@Jouramie] #4624
* Remove Rarecrow Locations from Night Market when Museumsanity is Disabled [@Jouramie] #5146
* Various Logic Fixes [@Jouramie, @agilbert1412] #4833 #4933 #4988 #4985 #5032 #5038 #5042 #4631 #5094 #5160
* Improvements to Item Groups and Start Inventory [@Jouramie] #4839 #5143
* Fixed Determinism Issues [@Jouramie, @Mysteryem] #4812 #4883
* Documentation Improvements [@Nocallia] #4800
* Performance Improvements and Refactoring [@Jouramie, @agilbert1412] #4239 #4762 #4320 #4916 #4909 #4922 #4991 #4911 #5025 #5107

### Subnautica

* Use less multiworld API [@Berserker66] #4977

### Terraria

* 1.4.4 and Calamity support [@Seldom-SE] #3847
* Fix inaccessible Leading Landlord achievement when getfixedboi is enabled [@Seldom-SE] #4958
* Remove 1.4.3-specific docs [@Seldom-SE] #5013

### The Messenger

* Add an FAQ [@alwaysintreble] #4718
* Add a Plando Guide [@alwaysintreble] #4719
* Fix indentation in setup guide [@alwaysintreble] #4959
* Do all empty state validation during portal shuffle [@alwaysintreble] #4971
* Swap options docstrings to use rst and add option groups [@alwaysintreble] #4913
* Add a component icon and description [@alwaysintreble] #4850
* More generous portal validation [@alwaysintreble] #5011

### The Wind Waker

* Don't Collect Nonprogression [@NewSoupVi] #4826
* Bug Fixes [@tanjo3] #4932, #4993, #5137
* Documentation Cleanup [@tanjo3] #4942
* Update Patch Class [@tanjo3] #5046
* Remove unnecessary items from slot data [@tanjo3] #5045
* Update Tournament Preset [@tanjo3] #5138

### The Witness

* Improve Options Page & Option Descriptions [@NewSoupVi] #4807 #4789
* Misc system changes [@NewSoupVi] #4257

### Timespinner

* Various Bug Fixes [@sgrunt] #4784, #4831, [@jarno458] #5084, [@Ehseezed] #5082, #4803

### TUNIC

* Entrance rando Direction Pairs + Decoupled [@ScipioWright] #3761, #5075
* Put in UT poptracker integration support [@ScipioWright] #4967, #5182, #5185
* Lock pre-placed Filler to play nicer with Progression Balancing [@ScipioWright] #4917
* Add Error Message when UT errors from an old APWorld [@ScipioWright] #4788
* Fix UT Issue with Fewer Shops Option [@ScipioWright] #4873

### Wargroove

* Made Wargroove an APWorld [@FlySniper] #4764, #5023, [@qwint] #5021
* Fix Communication Thread [@FlySniper] #5125

### Yoshi's Island

* Fix Piece of Luigi Goal not Registering Upon Receiving Final Piece [@PinkSwitch] #4709

## New Contributors

* @Omnises made his first contribution in #4871
* @TVV1GK made their first contribution in #4875
* @Emerassi made his first contribution in #4970
* @duckboycool made their first contribution in #4992
* @BlastSlimey made their first contribution in #3960
* @FlitPix made their first contribution in #4879
* @gerbiljames made their first contribution in #5121
* @DJ-lennart made their first contribution in #5123

**Full Changelog**: https://github.com/ArchipelagoMW/Archipelago/compare/0.6.1...0.6.2

