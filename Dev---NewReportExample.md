### Adding a New Report to Sirepo

* Create the model and view definitions in the application schema file.
* Add the reportPanel directive to the html template used by the angularjs route.
* Increment the global schema version.
* Update the application template python module to add the new model data to existing simulation files.
* Update the application package_data jinja template to use the new model values.
* Update the application pkcli python module to handle the output produced.

In the example below, we'll add a new report named farFieldPowerDensityReport which has the same fields as the powerDensityReport.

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
   <div data-report-panel="3d" data-model-name="farFieldPowerDensityReport" }}"></div>
  </div>
```

The schema version number needs to be changed so the web browser will request a new template, rather than using the existing cached template. Increment the version number in package_data/static/json/schema-common.json. Usually setting the current date is enough. If you make multiple changes in a day, add a prefix. ex. 20160717-3
```
    "version": "20160717",
```

Update the sirepo/template module for the application to add the new model to existing simulation data files:
```
def fixup_old_data(data):
    ...
    if 'farFieldPowerDensityReport' not in data['models']:
        data['models']['farFieldPowerDensityReport'] = data['models']['powerDensityReport'].copy()
        del data['models']['farFieldPowerDensityReport']['method']
```

Update the sirepo/template module to generate the
```
def generate_parameters_file(data, schema, run_dir=None, run_async=False):
    ...
    if 'report' in data:
        if data['report'] == 'farFieldPowerDensityReport':
            data['models']['powerDensityReport'] = data['models'][data['report']].copy()
            data['models']['powerDensityReport']['method'] = 2
```

Update the sirepo/pkcli/ module for the application to set any final arguments prior to running the simulation. In this case, the same values are used for\
 the powerDensityReport.

```
    elif data['report'] == 'powerDensityReport' or data['report'] == 'farFieldPowerDensityReport':
```

If the model has new fields which aren't already available in the generated python script, add the new values to the sirepo/package_data/<app>.py.jinja template. The model values are flattened into jinja variables, for example the model value powerDensityReport.verticalRange becomes the value {{ powerDensityReport_verticalRange }} in the jinja template.


