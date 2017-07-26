# Creating a new sirepo application

Let's add a new sirepo app, named "myapp".  Full source for the application can be found in the sirepo branch 
[hello-world](https://github.com/radiasoft/sirepo/tree/hello-world).

First, create the schema for the application. The myapp schema contains a model named "dog" with a few basic attributes.

`sirepo/package_data/static/json/myapp-schema.json`
```javascript
 {
    "enum": {
        "Gender": [
            ["male", "Male"],
            ["female", "Female"]
        ]
    },
    "model": {
        "dog": {
            "breed": ["Breed", "String"],
            "gender": ["Gender", "Gender"],
            "height": ["Height [cm]", "Float", null, "Distance from front paws to withers"],
            "weight": ["Weight [lbs]", "Float"]
        },
        "dogReport": {},
        "simulation": {
            "name": ["Name", "String"]
        },
        "simulationFolder": {
            "name": ["Folder Name", "String"]
        }
    },
    "view": {
        "dog": {
            "title": "Dog",
            "basic": [
                "breed",
                "weight",
                "height"
            ],
            "advanced": [
                "breed",
                "gender",
                "weight",
                "height"
            ]
        },
        "dogReport": {
            "title": "Dog Report",
            "advanced": []
        },
        "simulation": {
            "title": "Simulation",
            "advanced": [
                "name"
            ]
        },
        "simulationFolder": {
            "title": "New Folder",
            "advanced": [
                "name"
            ]
        }
    }
}
```

When a new simulation is created, the default-data.json file contains the initial values.

`sirepo/package_data/template/myapp/default-data.json`
```javascript
{
    "models": {
        "dog": {
            "breed": "Labrador Retriever",
            "gender": "female",
            "height": 50,
            "weight": 60.5
        },
        "dogReport": {},
        "simulation": {
            "folder": "/",
            "isExample": false,
            "name": "example",
            "outOfSessionSimulationId": "",
            "simulationId": "gLicZdXs",
            "simulationSerial": 1487981155340231
        }
    },
    "simulationType": "myapp",
    "version": "20170720.000000"
}
```

Next we'll need the javascript application which contains a angularjs controller for the source page and the application header.

`sirepo/package_data/static/js/myapp.js`
```javascript
'use strict';

var srlog = SIREPO.srlog;
var srdbg = SIREPO.srdbg;

SIREPO.app.config(function($routeProvider, localRoutesProvider) {
    if (SIREPO.IS_LOGGED_OUT) {
        return;
    }
    var localRoutes = localRoutesProvider.$get();
    $routeProvider
        .when(localRoutes.source, {
            controller: 'MyAppSourceController as source',
            templateUrl: '/static/html/myapp-source.html' + SIREPO.SOURCE_CACHE_KEY,
        });
});

SIREPO.app.controller('MyAppSourceController', function () {
    var self = this;
});

//TODO: too much boilerplate in the appHeader, move common parts to sirepo-components.js
SIREPO.app.directive('appHeader', function(appState, panelState) {
    return {
        restrict: 'A',
        scope: {
            nav: '=appHeader',
        },
        template: [
            '<div class="navbar-header">',
              '<a class="navbar-brand" href="/#about"><img style="width: 40px; margin-top: -10px;" src="/static/img/radtrack.gif" alt="radiasoft"></a>',
              '<div class="navbar-brand"><a href data-ng-click="nav.openSection(\'simulations\')">MyApp</a></div>',
            '</div>',
            '<div data-app-header-left="nav"></div>',
            '<ul class="nav navbar-nav navbar-right" data-login-menu=""></ul>',
            '<ul class="nav navbar-nav navbar-right" data-ng-show="isLoaded()">',
              '<li data-ng-class="{active: nav.isActive(\'source\')}"><a href data-ng-click="nav.openSection(\'source\')"><span class="glyphicon glyphicon-flash"></span> Source</a></li>',
            '</ul>',
            '<ul class="nav navbar-nav navbar-right" data-ng-show="nav.isActive(\'simulations\')">',
              '<li><a href data-ng-click="showSimulationModal()"><span class="glyphicon glyphicon-plus sr-small-icon"></span><span class="glyphicon glyphicon-file"></span> New Simulation</a></li>',
              '<li><a href data-ng-click="showNewFolderModal()"><span class="glyphicon glyphicon-plus sr-small-icon"></span><span class="glyphicon glyphicon-folder-close"></span> New Folder</a></li>',
            '</ul>',
        ].join(''),
        controller: function($scope) {
            $scope.isLoaded = function() {
                if ($scope.nav.isActive('simulations')) {
                    return false;
                }
                return appState.isLoaded();
            };
            $scope.showNewFolderModal = function() {
                panelState.showModalEditor('simulationFolder');
            };
            $scope.showSimulationModal = function() {
                panelState.showModalEditor('simulation');
            };
        },
    };
});
```

The myapp.js refers to the myapp-source.html file for the definition of the "Source" page.

`sirepo/package_data/static/html/myapp-source.html`
```html
<div class="container-fluid">
  <div class="row">
    <div class="col-md-6">
        <div data-basic-editor-panel="" data-view-name="dog"></div>
    </div>
    <div class="col-md-6">
      <div data-report-panel="parameter" data-model-name="dogReport"></div>
    </div>
  </div>
</div>
```
The myapp-source.html will arrange the dog editor and report.
***
[[images/hello-world-myapp.png]]
***
The server components are comprised of the application code generator (template/myapp.py) and the executor (pkcli/myapp.py).

`sirepo/template/myapp.py`
```python
# -*- coding: utf-8 -*-
u"""Myapp execution template.

:copyright: Copyright (c) 2017 RadiaSoft LLC.  All Rights Reserved.
:license: http://www.apache.org/licenses/LICENSE-2.0.html
"""

from __future__ import absolute_import, division, print_function
from pykern import pkcollections
from pykern import pkio
from pykern import pkjinja
from pykern.pkdebug import pkdc, pkdp
from sirepo.template import template_common

SIM_TYPE = 'myapp'

def copy_related_files(data, source_path, target_path):
    pass


def fixup_old_data(data):
    pass


def lib_files(data, source_lib):
    return []


def models_related_to_report(data):
    r = data['report']
    return [
        r,
        'dog',
    ]


def new_simulation(data, new_simulation_data):
    pass


def prepare_aux_files(run_dir, data):
    pass


def prepare_for_client(data):
    return data


def prepare_for_save(data):
    return data


def python_source_for_model(data, model):
    return ''


def resource_files():
    return []


def write_parameters(data, schema, run_dir, is_parallel):
    pkio.write_text(
        run_dir.join(template_common.PARAMETERS_PYTHON_FILE),
        '# python code goes here\n'
    )
```

`sirepo/template/myapp.py`
```python
# -*- coding: utf-8 -*-
"""Wrapper to run myapp from the command line.

:copyright: Copyright (c) 2017 RadiaSoft LLC.  All Rights Reserved.
:license: http://www.apache.org/licenses/LICENSE-2.0.html
"""
from __future__ import absolute_import, division, print_function
from pykern import pkio
from pykern.pkdebug import pkdp, pkdc
from sirepo import simulation_db
from sirepo.template import template_common
import sirepo.template.myapp as template

_SCHEMA = simulation_db.get_schema(template.SIM_TYPE)


def run(cfg_dir):
    with pkio.save_chdir(cfg_dir):
        exec(pkio.read_text(template_common.PARAMETERS_PYTHON_FILE), locals(), locals())
    data = simulation_db.read_json(template_common.INPUT_BASE_NAME)
    if data['report'] == 'dogReport':
        dog = data.models.dog
        res = {
            'title': 'Dog Height/Weight',
            'x_range': [0, 1],
            'y_label': 'y label',
            'x_label': 'x label',
            'x_points': [0, 1],
            'points': [
                [dog.height, dog.height],
                [dog.weight, dog.weight],
            ],
            'y_range': [0, max(dog.height, dog.weight)],
            'y1_title': _SCHEMA['model']['dog']['height'][0],
            'y2_title': _SCHEMA['model']['dog']['weight'][0],
        }
    else:
        raise RuntimeError('unknown report: {}'.format(data['report']))
    simulation_db.write_result(res)
```

Now the application is ready to be added to the sirepo configuration files:

`sirepo/feature_config.py`
```python
...
#: All possible codes
_ALL_CODES = ('srw', 'warppba', 'elegant', 'shadow', 'hellweg', 'warpvnd', 'myapp')
```

`sirepo/package_data/static/json/schema-common.json`
```javascript
    "appInfo": {
        "myapp": {
            "longName": "MyApp",
            "shortName": "MyApp"
        },
    ...
```

The app is ready to run. Start the sirepo server from the command line:

`$ sirepo service http`

Then open your web browser [http://localhost:8000/myapp](http://localhost:8000/myapp)


