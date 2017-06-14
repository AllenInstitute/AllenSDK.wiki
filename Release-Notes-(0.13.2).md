The 0.13.2 release is a major update for the Brain Observatory modules and data. All Brain Observatory NWB files have been regenerated, and a large number of new experiments have been released. All NWB files now contain demixed traces. These traces are used for neuropil subtraction and dF/F computation, so those traces are affected as well.

To replace your NWB files and get an updated list of experiments, metrics, and NWB files, find and rename the directory containing your BrainObservatoryCache manifest.  You should now re-run your scripts for accessing data and they will be re-downloaded.

To get new lists of experiments and metadata, please delete/rename the directory container the Brain Observatory manifest. The new files are a bit larger because of the new traces.

The cross-session alignment algorithm has been updated and re-run, so **all cell specimen IDs have changed**. We have built a mapping table to help map from previous cell IDs to new cell IDs available here: [cell_specimen_mapping.csv](http://api.brain-map.org/api/v2/well_known_file_download/590985414). For examples of how to download the file with the SDK and use it to map between IDs, see this [notebook](http://alleninstitute.github.io/AllenSDK/_static/examples/nb/cell_specimen_mapping.html).

The cell specimens table now has a large number of new features. Read the [technical whitepapers](http://help.brain-map.org/display/observatory/Documentation) on stimulus analysis to learn more.

Code changes include:
* a new receptive field analysis module ([receptive_field_analysis](http://alleninstitute.github.io/AllenSDK/allensdk.brain_observatory.receptive_field_analysis.html#module-allensdk.brain_observatory.receptive_field_analysis))
* a trace demixing algorithm ([demixer](http://alleninstitute.github.io/AllenSDK/allensdk.brain_observatory.html#module-allensdk.brain_observatory.demixer))
* a new convenience method: [get_ophys_experiment_stimuli()](http://alleninstitute.github.io/AllenSDK/allensdk.core.html#allensdk.core.brain_observatory_cache.BrainObservatoryCache.get_ophys_experiment_stimuli)
* a new method to get the cell specimen mapping table: [get_cell_specimen_id_mapping()](http://alleninstitute.github.io/AllenSDK/allensdk.api.queries.html#allensdk.api.queries.brain_observatory_api.BrainObservatoryApi.get_cell_specimen_id_mapping)
* new methods [get_pupil_location()](http://alleninstitute.github.io/AllenSDK/allensdk.core.html#allensdk.core.brain_observatory_nwb_data_set.BrainObservatoryNwbDataSet.get_pupil_location) and [get_pupil_size()](http://alleninstitute.github.io/AllenSDK/allensdk.core.html#allensdk.core.brain_observatory_nwb_data_set.BrainObservatoryNwbDataSet.get_pupil_size) to get pupil position and size for experiments with eye tracking data.
* [get_ophys_experiments()](http://alleninstitute.github.io/AllenSDK/allensdk.core.html#allensdk.core.brain_observatory_cache.BrainObservatoryCache.get_ophys_experiments) accepts a list of cell_specimen_ids as an additional filter
* [get_ophys_experiments()](http://alleninstitute.github.io/AllenSDK/allensdk.core.html#allensdk.core.brain_observatory_cache.BrainObservatoryCache.get_ophys_experiments) returns “acquisition_age_days” instead of “age_days”. The new field describes the age of the animal on the day of experiment acquisition.
* [get_experiment_containers()](http://alleninstitute.github.io/AllenSDK/allensdk.core.html#allensdk.core.brain_observatory_cache.BrainObservatoryCache.get_experiment_containers) no longer returns “age_days”.

To find out more, take a look at our [CHANGELOG](http://github.com/AllenInstitute/AllenSDK/blob/master/CHANGELOG.md).