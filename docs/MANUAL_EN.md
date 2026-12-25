Fahrtenheld – User Manual (English)

This manual is intended for publication in the GitHub repository. Please commit the entire content below this section as the file docs/MANUAL_EN.md in the repository Black-Perl/Fahrtenheld and link it from the README (alongside the German version docs/HANDBUCH_DE.md). GitHub renders the warning box below automatically as a framed box with an exclamation mark.



Fahrtenheld – User Manual

Fahrtenheld is an electronic logbook for the self-employed. All data stays on your device; the app needs no account and does not open network connections of its own. The German version of this manual is available at docs/HANDBUCH_DE.md.

Before first use – please read



>[!WARNING]
>Important note on trip recording
>
>The safest way to record trips is a manual start and a manual stop. However, as soon as the app is running (even in the background), automatic trip detection works as well. If the app is not stopped in the background, bus rides and rides as a passenger would also be recorded as trips automatically.

Recommendation: keep automatic detection running only while you are driving your company car or your own vehicle. As a passenger, in a carpool or on public transport, stop the recording beforehand, or void the accidentally recorded trip afterwards in the editor (see section "Voiding trips"). The same note appears as a dialog when the app starts; there you can switch it on or off with the checkbox "Show at start". Once switched off, it only reappears once after each new app version has been installed.

1. Initial setup





Create your vehicle under "Vehicles" with its current odometer reading.



Grant the requested permissions (precise location, activity recognition, notifications) and the battery exemption for reliable recording.



The "Setup check" in the settings shows at any time which items are still missing; missing items can be corrected directly there.

2. Recording trips

Manually (recommended)

On the main screen, tap the button to start recording with the selected vehicle. The status window shows duration and distance live; end the trip there with "Stop". Recording continues in the background until you stop it.

Automatically

As soon as the app is running (even in the background), it detects vehicle movement automatically and starts recording on its own. Standing in a traffic jam does not end the trip (seven-minute grace period). After leaving the vehicle, the trip ends automatically as soon as walking is detected (usually after two minutes). A manual stop is possible at any time.

Rides as a passenger and on public transport

If automatic detection is running while you are riding as a passenger, on a bus or in other means of transport, the app records these movements as a trip as well (see the warning box above). Stop the recording before such rides, or void the trip afterwards.

3. Classifying and editing trips





Swipe right in the list to classify a trip as private; the quick buttons on the list entry classify private and B2B directly.



Swipe left to open the details editor. For business trips, destination, a concrete purpose and the business partner are mandatory.



The editor offers templates, a quick selection of the destination from the addresses stored in the settings (home, business site) and suggests the destination address automatically from the GPS data (editable; usually unavailable in the emulator or without Google Play services).



Without a recording, capture trips completely manually via the menu item "Record trip manually" (date, start and end time, kilometres, optional odometer reading). Manually created trips are marked as such in the log.

4. Voiding trips

False starts and accidentally recorded trips (for example a ride as a passenger) are voided in the editor via "Void trip"; this is possible before and after classification. Voided trips are not deleted: they remain visible in the logbook with an audit entry, but no longer count towards statistics and exports. Restoring is not intended; every change is recorded in a tamper-proof audit log.

5. Vehicles and costs

Fahrtenheld keeps the odometer reading per vehicle; calibration corrects deviations. Costs (fuel, insurance, maintenance, other) are recorded per vehicle, insurance premiums optionally as monthly, quarterly or annual premiums. From the costs and the kilometres driven, the app calculates a cost rate per kilometre.

6. Statistics

The statistics show weekly, monthly and yearly evaluations with kilometres per category, business share, costs, cost rate and the tax value of the private share. Voided trips are excluded.

7. Backup and export





Automatic daily full backup of the database per business year into the app folder; nothing is overwritten. Database export and import as well as an immediate backup are available in the settings.



Exports as PDF (for the tax office), as a CSV logbook and as a simplified DATEV export; all exports are generated entirely on the device.

8. Year-end assistant

Before the new calendar year, the assistant compares the 1 per cent flat-rate method with the logbook method and recommends one method. The choice applies to the whole year and must be made before the year starts.

9. Settings

Language (German or English), fixed addresses for the destination quick selection, backup, exports, setup check, battery assistance, year-end assistant, plus the "Support" and "Manual" buttons. The support button lets you contact the developer: it opens the app's GitHub pages, where you can create an issue (for example a bug report) or a pull request. The manual button opens the GitHub repository containing this manual.

10. Licence, trial phase and subscription

The app is fully functional for 14 days (trial phase). After that, new recordings, manual entry and additional vehicles require an annual subscription; existing data remains viewable and exportable at any time without a subscription. Purchases can be reactivated via "Restore purchases"; subscription management takes place in Google Play.

11. Privacy

All trips, costs and settings are stored exclusively in a local SQLite database on your device. The app contains no advertising and no analytics SDKs and offers no accounts. One exception: when the destination address is determined automatically, your device's geocoder system service passes the coordinates of the trip destination to a Google service if Google Play services are available; the result is an editable suggestion. Details are governed by the privacy policy.
