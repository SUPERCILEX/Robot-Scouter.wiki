### Changelog

Changelog for 1.1.2

	* RS v1.1.2 comes with several enhancements that should improve the spreadsheet exporting experience:
		
		* The Export to spreadsheet menu item has been renamed to Export spreadsheet
		* The Export spreadsheet menu item is now the first item to reduce clicks
		* Decreased memory footprint and improved spreadsheet exporting performance
		* Improved share dialog messages
		
	* The usual round of bug fixes mostly centered around spreadsheet exporting:
	
		* Fixed bug where the main average sheet would sometimes show 10000% instead of 100% for a TRUE/FALSE value
		* Fixed bug where starting several exports in a row would result in wonky notification behavior (more detailed explanation here:`17c3382 <https://github.com/SUPERCILEX/Robot-Scouter/commit/17c338228326ff01a9256d3233008959f4b847a4>`_)
		* Fixed issues related to previous exporting crashes when exporting new data
		* Fixed share "Call To Action" button still using hard-coded 2521 - SERT value instead of the actual name of the team being imported
		* Fixed team media year not being updated correctly
		* Fixed various other crashes
		
Changelog for 1.1.1

	* This is a minor release focusing mainly on spreadsheet exporting fixes:

		* Fixed various exporting crashes due to chart bugs
		* Fixed team charts overlapping
		* Fixed export file being visible even though it wasn't ready to be used
		
	* Other minor fixes and improvements:

		* You can now long press any team photo to change it
		* Prettified license names and added Apache POI to the list
		
Changelog for 1.1.0

	* Highlights

		* The spreadsheet exporting experience has been completely resigned
		* Added charts to the spreadsheet
		* You can now add pictures of a team's robot directly from Robot Scouter! On top of that, those pictures can be shared with The Blue Alliance to help the greater community!
	
	* Minor improvements

		* Made long team names look much better in tablet mode
		* Reset buttons in the template editor now scroll out of the way
		* Added a button to remove all metrics and start fresh in the template editor
		* The Select all SnackBar now shows up after only two teams have been selected instead of three

	* Bug fixes

		* Fixed screen not scrolling up in tablet mode when attempting to type something
		* Offline. Data will be saved SnackBar doesn't show up on each screen rotation anymore (regression introduced in the tablet layout refactor)
		* Fixed some crashes when opening a team's scouts
		* Fixed bug where exporting a spreadsheet wouldn't always pull the latest data from all devices
		* Fixed bug where the unit in the counter metric wouldn't always be visible
		* Fixed teams occasionally being ordered incorrectly in the main team list
		
Changelog for 1.0.5

	* Fixed various crashes and updated internal dependencies
	
Changelog for 1.0.4 

	* Scout templates are no longer deleted when all teams are deleted
	* Fixed bug where creating a new team on a device that didn't create the template wouldn't use it
	* Fixed crash when editing a deleted template on another device
	* Fixed crash when creating new template
	* Fixed bug where tapping the reset template buttons would also tap the list of metrics behind them
	
Changelog for 1.0.3

	* Fixed crash and improved performance when creating new scout
	* Fixed possible mistake where scouts were deleted when merging teams
	
Changelog for 1.0.2

	* Fixed bug introduced in `d3a349b <https://github.com/SUPERCILEX/Robot-Scouter/commit/d3a349b08ccdce4ff31b4912ca5e6db37fbcf9fa>`_ where the db writes wouldn't occur for some reason.
	
Changelog for 1.0.1

	* Fix item selector item order not being respected
	
Changelog for 1.0.0
	
	* This is the first official release of Robot Scouter