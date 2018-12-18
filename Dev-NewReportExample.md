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
  <div data-ng-if="source.srwService.isElectronBeam()" class="col-md-6 col-xl-4">
   <div data-report-panel="3d" data-model-name="farFieldPowerDensityReport"></div>
  </div>
```


Update the sirepo/template module for the application to add the new model to existing simulation data files. In this case we'll copy the appropriate settings from the existing powerDensityReport which already exists in the application data files.
```
def fixup_old_data(data):
    ...
    if 'farFieldPowerDensityReport' not in data['models']:
        data['models']['farFieldPowerDensityReport'] = data['models']['powerDensityReport'].copy()
        del data['models']['farFieldPowerDensityReport']['method']
```

On a dev VM, to trigger a schema fixup, change the modified date on the schema-common.json file, in the bash terminal:
```
$ touch sirepo/package_data/static/json/schema-common.json
```

This example doen't require any changes to the application's jinja template. Instead, the model values will get copied into the existing powerDensityReport model prior to generating the python code. Edit the template/srw.py file and make these changes:
```

_DATA_FILE_FOR_MODEL = pkcollections.Dict({
    ...
    'farFieldPowerDensityReport': {'filename': 'res_pow.dat', 'dimension': 3},
...

def _generate_parameters_file(data, schema, run_dir=None, run_async=False):
    ...
    if 'report' in data:
        if data['report'] == 'farFieldPowerDensityReport':
            data['models']['powerDensityReport'] = data['models'][data['report']].copy()
            data['models']['powerDensityReport']['method'] = 2
...

def _generate_srw_main(data, plot_reports):
    ...
    if (run_all and source_type != 'g') or report == 'powerDensityReport' or report == 'farFieldPowerDensityReport':
...
```

If the model has new fields which aren't already available in the generated python script, add the new values to the sirepo/package_data/parameters.py.jinja jinja template. The model values are flattened into jinja variables, for example the model value `powerDensityReport.verticalRange` would be referenced as `{{ powerDensityReport_verticalRange }}` in the jinja template.

[[images/far-field-report.png]]
