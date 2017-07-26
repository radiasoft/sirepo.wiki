# Creating a new sirepo application

Let's add a new sirepo app, named "myapp".  Full source for the application can be found in the sirepo branch 
[hello-world](https://github.com/radiasoft/sirepo/tree/hello-world).

First, create the schema for the application. The myapp schema contains a model named "dog" with a few basic attributes.

`sirepo/package_data/static/json/myapp-schema.json`
```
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
```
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