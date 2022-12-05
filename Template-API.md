A
[sirepo.template](https://github.com/radiasoft/sirepo/blob/master/sirepo/template/__init__.py)
wraps a code. The wrapper normalizes the interface to the code with
standard APIs.

### Overview

A sirepo.template is a module that is accessible via
[sirepo.template.import_module](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/template/__init__.py#L15),
which returns a module object, but should be treated abstractly (to
future proof purposes). Templates provide APIs for a code to a
specific set of modules. Most APIs run inside the Job Agent process
(see
[Job System Architecture Overview](Job-system-architecture-overview)),
but some APIs run directly in the server. (We are trying to eliminate
that.)

### API Definitions


### API Calls

As of this writing, all calls to templates are originated from these modules:

- [job_cmd](https://github.com/radiasoft/sirepo/blob/master/sirepo/pkcli/job_cmd.py)
  calls APIs:
  - analysis_job_* via
    [template_common.analysis_job_dispatch](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/template/template_common.py#L271)
    via [_do_analysis_job](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L155)
  - background_percent_complete via
    [_do_compute](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L67)
    and [_do_sbatch_status](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L266)
  - get_data_file via [_do_download_data_file](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L159)
  - post_execution_processing via [_on_do_compute_exit](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L305)
  - prepare_sequential_output_file via [_do_sequential_result](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L281)
  - prepare_simulation
    via [simulation_db.prepare_simulation](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/simulation_db.py#L428)
    via [_do_compute](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L121)
  - remove_last_frame via [_do_cancel](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L115)
  -
  - sim_frame_* or sim_frame via
    [template_common.sim_frame_dispatch](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/template/template_common.py#L652)
    via [_do_get_simulation_frame](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L246)
  - stateful_compute_* via
    [template_common.stateful_compute_dispatch](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/template/template_common.py#L674)
    via [_do_stateful_compute](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L290)
  - stateless_compute_* via
    [template_common.stateless_compute_dispatch](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/template/template_common.py#L685)
    via [_do_stateless_compute](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L294)
- [server](https://github.com/radiasoft/sirepo/blob/master/sirepo/server.py)
  calls APIs:
  - fixup_old_data
    via [sim_data](https://github.com/radiasoft/sirepo/blob/master/sirepo/sim_data/__init__.py)
    via
    [simulation_db.save_simulation_json](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/simulation_db.py#L533),
    [simulation_db.validate_serial](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/simulation_db.py#L793),
    and
    [simulation_db.read_simulation_json](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/simulation_db.py#L492)
    via many API calls in server
  - import_file via [api_importFile](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L297)
  - new_simulation via [api_newSimulation](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L422)
6a7c9027cb23c26ced5c3/sirepo/server.py#L651)
  - prepare_for_client via
    [api_copyNonSessionSimulation](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L63),
    [api_copySimulation](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L97),
    [api_importFile](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L297),
    [api_newSimulation](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L422),
    [api_saveSimulationData](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L494), and
    [api_simulationData](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L507)
  - prepare_for_save (srw only) via same calls as fixup_old_data
  - python_source_for_model via [api_pythonSource](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L447)
  - validate_file via [api_uploadFile](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/server.py#L651)
- SRW unique case:
  - [sirepo.template.srw.import_file](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/template/srw.py#L530)
creates a computeJob to import python. This was to isolate code before
the introduction of statefullCompute.
