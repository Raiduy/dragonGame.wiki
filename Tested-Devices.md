The table below shows on which mobile devices Android Runner and its profilers were tested and whether there are any known issues.

| Device/Profiler             	| Trepn                                                	| BatteryStats 	| Perfetto*      	|
|-----------------------------	|------------------------------------------------------	|--------------	|----------------	|
| LG Nexus 5X (Android 8.1.0) 	| No, energy consumption measurements always return 0. 	| Yes          	| N/A 	|
| Samsung Galaxy J7 Duo       	| No, energy consumption measurements always return 0. 	| Yes          	| N/A 	|
| Google Pixel 3              	| No, energy consumption measurements always return 0. 	| Yes          	| Yes            	|
| Google Pixel 5G             	| No, energy consumption measurements always return 0. 	| Yes          	| Yes            	|


\* Please note that Perfetto may not be suited for doing energy consumption measurements, see [https://github.com/S2-group/android-runner/tree/master/AndroidRunner/Plugins/perfetto#limitations-issues--caveats](here).
