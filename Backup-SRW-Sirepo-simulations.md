# Backup SRW-Sirepo simulations

Currently Sirepo operates with the cookies saved in a browser to identify users, and therefore it's possible that you may lose all your calculations if the browser's cache/cookies were cleaned, or if you use another browser to access the Sirepo server. When the calculations you are doing are important and should be referenced in the future, it's highly recommended to backup your data.

The best way to backup your calculations is to use JSON exporting feature. JSON is a native format which Sirepo uses to store and exchange simulations’ data and configuration.

Export JSON file:
--
- Click the wheel in the top right corner of the page and then click <kbd>Export JSON Data File</kbd>:
![Export JSON snapshot](images/srw_export.png)
- If you use tabulated undulator, please download and save the corresponding `magn_meas_*.zip` files.
- If you use any height profile error `.dat` files, download and save them too.

Import JSON file:
--
The exported JSON file can be imported to the same Sirepo server, or even to another server, which provides a great way to transfer simulations between the servers.
- Go to the desired Sirepo server, e.g. https://beta.sirepo.com/light.
- Go to the expert mode by clicking <kbd>Expert users only</kbd> button.
- On the simulations list page click <kbd>Import</kbd> button.
- In the pop-up window click <kbd>Choose File</kbd>/<kbd>Browse</kbd> button, select the desired JSON file and click <kbd>Import File</kbd> button:
![Import JSON snapshot](images/srw_import.png)
- You will be redirected to the page with the imported simulation.
- Upload your `magn_meas_*.zip` and `.dat` files if you have them.

Notes:
--
- Export to Python may be useful as well, but there is no 100% guarantee that you will import it back to Sirepo correctly since optical elements names will be replaced by default values and some parameters may be processed incorrectly.