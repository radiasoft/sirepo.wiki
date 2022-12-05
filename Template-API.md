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

As of this writing, all calls to templates are originated from these modules:

- [job_cmd](https://github.com/radiasoft/sirepo/blob/master/sirepo/pkcli/job_cmd.py)
  calls APIs:
  - background_percent_complete via
    [_do_compute](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L67)
    and [_do_sbatch_status](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L266)
  - remove_last_frame via [_do_cancel](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L115)
  - get_data_file via [_do_download_data_file](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L159)
  - prepare_sequential_output_file via [_do_sequential_result](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L281)
  - post_execution_processing via [_on_do_compute_exit](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L305)
  - prepare_simulation via
    [_do_compute](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/pkcli/job_cmd.py#L121)
    via [simulation_db.prepare_simulation](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/simulation_db.py#L428)
- [server](https://github.com/radiasoft/sirepo/blob/master/sirepo/server.py)
- [sim_data](https://github.com/radiasoft/sirepo/blob/master/sirepo/sim_data/__init__.py)
  - fixup_old_data: ad hoc calls (elegant, srw)
- [simulation_db](https://github.com/radiasoft/sirepo/blob/master/sirepo/simulation_db.py)
  - prepare_simulation: write_parameters
  - save_simulation_json: prepare_for_save (srw)
- unique case:
[sirepo.template.srw.import_file](https://github.com/radiasoft/sirepo/blob/fff84e63327ff0c88036a7c9027cb23c26ced5c3/sirepo/template/srw.py#L530)
creates a computeJob to import python. This was to isolate code before
the introduction of statefullCompute.

### Run

runSimulation

runStatus

write_parameters

downloadData get_data_file

### Results


Business Logic

New Sim

Import Input File

Sim DB API
