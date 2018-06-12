The 0.14.5 release coincides with the release of additional mouse electrophysiology and morphology data in the Allen Cell Types Database. We have simplified the data structure returned by get_cells() to be more flat, so you will be prompted to update your manifest. To use the simpler format and access the new data, remove the following files:

* ``CellTypesCache()`` ``manifest.json``
* ``cells.json``
* ``ephys_features.csv``
* ``morphology_features.csv``

We have also simplified the data structure returned by get_experiments(), so you will be prompted to update your connectivity manifest. To use the simpler format and access the new data, remove the following files:

* ``MouseConnectivityCache()`` ``manifest.json``
* ``experiments.json``

Additional changes:

* increased pandas minimum version to 0.17, removed the upper limit
* added regression tests to the Brain Observatory analysis modules to ensure py3/py2 numerical compatibility.