The Allen Brain Observatory – Visual Coding is the first standardized in vivo survey of physiological activity in the mouse visual cortex, featuring representations of visually evoked calcium responses from GCaMP6-expressing neurons in selected cortical layers, visual areas, and Cre lines.  All of this data is now available to everyone in Amazon S3.
We are excited to make the motion-corrected calcium fluorescence videos for all recording sessions available in S3 so that users can systematically test their own analysis algorithms on the entire data set without having to ship physical hard disks.   Users also have access to the Neurodata Without Borders (NWB) files containing raw and baseline-corrected fluorescence traces extracted by the Allen Institute for comparison.

## Experiment Organization

In this data set, we record from a single population of neurons while the mouse passively observes a battery of visual stimuli in three separate ~90 min. sessions.  The three sessions consist of interleaved presentations of the following stimuli:

* drifting gratings, natural movies (clip 1, clip 3)
* static gratings, natural movies (clip 1), natural scenes/images
* locally sparse noise, natural movies (clip 1, clip 2)

We call the combination of the three recordings from a single population of neurons an “experiment container.”  Each session has a separate NWB file with cell-level response data, for a total of 3 NWB files in each experiment container. 
Learn more about the design of the experiment, the stimulus protocol of each session, and the organization of the data on our [web site](http://observatory.brain-map.org/visualcoding) and in our [technical whitepapers](http://help.brain-map.org/display/observatory/Documentation). 

## Access Data in S3 via Allen SDK

The Allen Brain Observatory data set is hosted on Amazon Web Services (AWS) in an S3 bucket. In order to use the data set, you need to have an AWS account. You can create an AWS account by following [these instructions](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/). 

### Bucket Organization

The S3 bucket is located here: [arn:aws:s3:::allen-brain-observatory](https://console.aws.amazon.com/s3/buckets/allen-brain-observatory/).  It is organized as follows:

```
visual-coding-2p
├── manifest.json              # used by AllenSDK to look up file paths
├── experiment_containers.csv  # metadata for each container (area, imaging depth, etc)
├── ophys_experiments.csv      # metadata for each experiment session 
├── ophys_experiment_data      # traces, running speed, etc per experiment session
│   ├── <experiment_id>.nwb                 
│   └── ...      
├── ophys_experment_analysis   # analysis files per experiment session
│   ├── <experiment_id>_<session_name>.h5   
│   └── ...                 
└── ophys_movies               # motion-corrected video per experiment session
    ├── ophys_experiment_<experiment_id>.h5 
    └── ...                            
```

### Jupyter Notebook Launch Instructions

The instructions below walk through the steps necessary for creating a Jupyter notebook instance and using this data set.  A couple important points:

1. The template below uses a customized AWS SageMaker template that comes preconfigured with a large number of environments.  We pre-installed allensdk into the `conda_python2` and `conda_python3` environments 
2. Make sure you create your instance in the us-west-2 region -- that's where our bucket lives.

**Option 1: Create a Jupyter Notebook Instance via a Launch Button**

1. Click on [![](https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=us-west-2#/stacks/new?stackName=allen-brain-observatory&templateURL=https://s3-us-west-2.amazonaws.com/allen-brain-observatory-templates/cloudformation/allen-brain-observatory-sagemaker.yml)
2. Enter values for Stack name (default is allen-brain-observatory) and Username
3. Continue clicking next until you get to the review page.
4. On the review page, check the checkbox that allows the AWS Cloudformation to create roles and click on Create.
You will be redirected to the Cloudformation page. Wait for the template to be created.

You can check the status of the notebook instance [in the SageMaker console](https://us-west-2.console.aws.amazon.com/sagemaker/home?region=us-west-2#/notebook-instances). The URL of the notebook instance is the following: https://allen-brain-observatory-[USERNAME].notebook.us-west-2.sagemaker.aws/tree.

**Option 2: Create a Jupyter Notebook Instance via the AWS CLI**

1. Install the AWS CLI by following [these instructions](https://docs.aws.amazon.com/cli/latest/userguide/installing.html).
2. Configure your machine to use your AWS account by following [these instructions](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html).
3. Download the template from [here](https://s3-us-west-2.amazonaws.com/allen-brain-observatory-templates/cloudformation/allen-brain-observatory-sagemaker.yml).
4. Run the following command in the directory where you downloaded the template and wait for the instance to be created.
```
aws cloudformation create-stack --stack-name allen-brain-observatory --parameters ParameterKey=Username,ParameterValue={username} --template-body file://./allen-brain-observatory-sagemaker.yml --capabilities CAPABILITY_IAM
```
You can check the status of the notebook instance [here](https://us-west-2.console.aws.amazon.com/sagemaker/home?region=us-west-2#/notebook-instances). The URL of the notebook instance is the following: https://allen-brain-observatory-[USERNAME].notebook.us-west-2.sagemaker.aws/tree

## Play with the Data

Once your notebook is running (remember to use the `conda_python2` or `conda_python3` environment!), you can access frames of a video like this:

```python
# imports 
import h5py
import matplotlib.pyplot as plt
from allensdk.core.brain_observatory_cache import BrainObservatoryCache
%matplotlib inline
```
```python
# find an ophys experiment
boc = BrainObservatoryCache(manifest_file='/data/allen-brain-observatory/visual-coding-2p/manifest.json')
exps = boc.get_ophys_experiments()
exp = exps[0]
```
```python
# pull some frames out of the movie
movie_path = '/data/allen-brain-observatory/visual-coding-2p/ophys_movies/ophys_experiment_%d.h5' % exp['id']
f = h5py.File(movie_path,'r')
frames = f["data"][:10,:,:]
f.close()
plt.imshow(frames[0])
plt.show()
```

You can also access the dF/F traces of an experiment like this:
```python
ds = boc.get_ophys_experiment_data(exp['id']
t, dff = ds.get_dff_traces()
plt.plot(t, dff[0])
plt.show()
```
For more detailed examples, take a look at the [Allen SDK documentation page](http://alleninstitute.github.io/AllenSDK/brain_observatory.html).

## Contact
If you have questions about the data or the Allen SDK, open an issue on the Allen SDK issue tracker or ask a question on Stack Overflow with the ‘allen-sdk’ tag.

## License
The data in this data set is provided under a non-commercial use policy.  Look at our terms of use for more details: http://www.alleninstitute.org/legal/terms-use/.
