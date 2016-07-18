### Adding a New Report to Sirepo

Creating a new Sirepo report requires updating the application schema, html template, and application python template. Below are the steps required:

* Create the model and view definitions in the application schema file.
* Add the reportPanel directive to the html template used by the angularjs route.
* Increment the global schema version.
* Update the application template python module to add the new model data to existing simulation files.
* Update the application package_data jinja template to use the new model values.
* Update the application pkcli python module to handle the output produced.

As an example, we'll add a new report to the SRW application named farFieldPowerDensityReport which has the same fields as the powerDensityReport. This model will always use the "far field" setting when generating the power density report.

Create a new model and view in the application schema, srw-schema.json:
```
"model": {
  ...
  "farFieldPowerDensityReport": {
    "distanceFromSource": ["Distance From Source [m]", "Float"],
    "horizontalPosition": ["Horizontal Center Position [mm]", "Float"],
    "horizontalRange": ["Range of Horizontal Position [mm]", "Float"],
    "verticalPosition": ["Vertical Center Position [mm]", "Float"],
    "verticalRange": ["Range of Vertical Position [mm]", "Float"],
    "precision": ["Relative Precision", "Float"],
    "horizontalPointCount": ["Number of Points vs Horizontal Position", "Integer"],
    "verticalPointCount": ["Number of Points vs Vertical Position", "Integer"]
  },
  ...
},
"view": {
 ...
  "farFieldPowerDensityReport": {
      "title": "Far Field Power Density Report",
      "basic": [],
      "advanced": [
          "distanceFromSource",
          [
              ["Horizontal", [
                  "horizontalPosition",
                  "horizontalRange",
                  "horizontalPointCount"
              ]],
              ["Vertical", [
                  "verticalPosition",
                  "verticalRange",
                  "verticalPointCount"
              ]]
          ],
          "precision"
      ]
  },
  ...
}
```

Add the following to the html template used by the angularjs route. In this case srw-source.html:
```
  <div class="col-md-6 col-xl-4">
   <div data-report-panel="3d" data-model-name="farFieldPowerDensityReport"></div>
  </div>
```

The schema version number needs to be changed so the web browser will request a new template, rather than using the existing cached template. Increment the version number in package_data/static/json/schema-common.json. Usually setting the current date is enough. If you make multiple changes in a day, add a prefix. ex. 20160717-3. Any time you change an html template, you'll need to increment the version.
```
    "version": "20160717",
```

Update the sirepo/template module for the application to add the new model to existing simulation data files. In this case we'll copy the appropriate settings from the existing powerDensityReport which already exists in the application data files.
```
def fixup_old_data(data):
    ...
    if 'farFieldPowerDensityReport' not in data['models']:
        data['models']['farFieldPowerDensityReport'] = data['models']['powerDensityReport'].copy()
        del data['models']['farFieldPowerDensityReport']['method']
```

This example doen't require any changes to the application's jinja template. Instead, the model values will get copied into the existing powerDensityReport model prior to generating the python code.
```
def generate_parameters_file(data, schema, run_dir=None, run_async=False):
    ...
    if 'report' in data:
        if data['report'] == 'farFieldPowerDensityReport':
            data['models']['powerDensityReport'] = data['models'][data['report']].copy()
            data['models']['powerDensityReport']['method'] = 2
```

Update the sirepo/pkcli module for the application to set any final arguments prior to running the simulation. In this case, the same values are used for the powerDensityReport.

```
    ...
    elif data['report'] == 'powerDensityReport' or data['report'] == 'farFieldPowerDensityReport':
        ...
```

If the model has new fields which aren't already available in the generated python script, add the new values to the sirepo/package_data jinja template. The model values are flattened into jinja variables, for example the model value `powerDensityReport.verticalRange` would be referenced as `{{ powerDensityReport_verticalRange }}` in the jinja template.

[[images/far-field-report.png]]
