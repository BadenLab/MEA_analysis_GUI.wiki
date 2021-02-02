In the following I describe the common steps for the spikesorting of 3Brain 
 # 1. Requirements <br />
 1.1.  [Spikeinterface](https://github.com/SpikeInterface) <br />
 1.2. [Herdingspikes2](https://github.com/mhhennig/HS2/tree/master/herdingspikes) <br />

# Code <br />
### Imports
```python
import matplotlib.pyplot as plt 
import numpy as np 
import time 
import sys, os 

import spikeextractors as se 
import spiketoolkit as st 
import spikesorters as ss 
import spikewidgets as sw 


``` 


### Create Extractor 
```python
raw_file = 'D:\\ExampleFolder\\Example_Recording.brw' 
RX = se.BiocamRecordingExtractor(raw_file, verbose=True)
```
This creates the recording extractor which allows us to perform several preprocessing steps with on the recording <br />
Now we can plot an example timeseries <br />
```python
fig0, ax1 = plt.subplots(figsize=(30, 8))
sw.plot_timeseries(RX, channel_ids = [190], figure = fig0, ax = ax1, trange=[begin_s, end_s])
ax1.set_ylim(1800,2100) #We set the ylimits here, because originally the ylims are way off, maybe a bug...
```
![Raw trace](https://github.com/BadenLab/MEA_analysis_GUI/blob/master/Example_analysis/Raw_trace.PNG)

### Remove trigger channel <br />
This is usually channel 0,1 if no ROI was selected <br />
```python
RX_filtered = st.preprocessing.remove_bad_channels(RX,bad_channel_ids=[0,1])
```
### Normalize<br />
Works only if used with the native values from the HS2 spike detection code, as shown below, for documentation see[here](https://github.com/SpikeInterface/spiketoolkit/issues/432).
```python
RX_normalized = st.preprocessing.normalize_by_quantile(recording = RX, scale=20,median=0.0, q1=0.05, q2=0.95)
```
### Common reference
We cant do that at the moment as we cant normalise
To reduce common noise, we filter the signals of all channels based on the average signal across all channels<br />
```python
RX_car = st.preprocessing.common_reference(RX_normalized, reference='average')
```
### Bandpass filtering
```python
RX_bp = st.preprocessing.bandpass_filter(RX_filtered , freq_min=300, freq_max=6000)
fig1, ax1 = plt.subplots(figsize=(30, 8))
sw.plot_timeseries(RX_bp, channel_ids = [190], figure = fig1, ax = ax1,  trange=[begin_s, end_s])
```
![Raw trace](https://github.com/BadenLab/MEA_analysis_GUI/blob/master/Example_analysis/Bandpass_filter.PNG)

### Example detection
We can run a detection algorithm on the chunk of the trace to see if/how spikes are detected (depending on thresholds) <br />
```python
fig2, ax1 = plt.subplots(figsize=(30, 8))
sw.plot_timeseries(RX_bp, channel_ids = [190], figure = fig2, ax = ax1,  trange=[begin_s, end_s])
min_y = ax1.get_ylim()
min_y = min_y[0]
nr_spikes = len(test_spiketrain)
raster_y = np.ones(nr_spikes)*min_y+1
ax1.scatter(test_spiketrain/freq+w_b,raster_y)
```
![Spike detection](https://github.com/BadenLab/MEA_analysis_GUI/blob/master/Example_analysis/Spike_detection.PNG)
### Sorting
Choose the spikesorter of your choice (we usually use Herdingspikes2), note that the spikesorters have to be installed seperately <br />
```python
Sorter = ss.sorter_dict['herdingspikes']
hs = Sorter(recording=RX_bp, output_folder='D:\\ExampleFolder\\output_folder')
```
We can change the parameters for the spikesorting, after having a look at the default parameters: <br />
```python
p = hs.default_params()
print(p)
```
Next, we change some parameters as we have already filtered the signal, and because of the normalization, the detection threshold should be smaller than suggested <br />
```python
p['clustering_bandwidth'] = 5.0
p['detect_threshold'] = 20
p['filter'] = False
p['pre_scale'] = True  #Check if error message pops up and set it to false in that case... not sure whats going on exactly
hs.set_params(**p)
```
Finally, run the spikesorting: <br />
```python
print('\nRunning herdingspikes')
runtime = hs.run()
print('Sorting took {}s'.format(runtime))
```

After spikesorting, we can have a look at the results, for example get an overview over the spiketrains of different clusters: <br />
For that, we need to create a Sorting Extractor object: <br />
```python
Hs2_results = se.HS2SortingExtractor('E:\\Example_Folder\\output_folder\\HS2_sorted.hdf5') #This is the output file containing the spikesorting results
fig1, ax1 = plt.subplots(figsize=(30, 8))
sw.plot_rasters(Hs2_results,ax=ax1)
```
![spiketrains](https://github.com/BadenLab/MEA_analysis_GUI/blob/master/Example_analysis/Spiketraces.PNG)


Its a bit silly, but if you want to redo the spikesorting, this, to my knowledge, cant be done with the recording extractor object, <br /> 
because this runs both: the spike detection (which takes most time) and the spikesorting, which is faster (depending on number of spikes) <br />
Luckily, we can load the file which contains the information about detected spikes using the original HS2 functions <br />
```python
import herdingspikes as hs2
from herdingspikes.probe import BioCam
Probe = BioCam(raw_file, masked_channels=None) #The raw file refers to the BIOCAM .brw file containing the recording
```
In the following, the set parameters have to match the ones defined when running the spikedetection above (cutout_start,cutout_times...)<br />
```python
cutout_start = 4
cutout_end = 14
cutout_length = cutout_end+cutout_start+1
threshold = 4
to_localize = True
out_file = 'E:\\Example_Folder\\output_folder'
hs2_dec = hs2.HSDetection(Probe, left_cutout_time=0.3, right_cutout_time=1.8 ,file_directory_name=out_file, save_all=False)
hs2_dec.LoadDetected(file_name='E:\\Example_Folder\\output_folder\\HS2_detected.bin')
nr_spikes = len(hs2_dec.spikes)
```

Lets plot an overview over the detected spikes in the recording <br />
```python
plt.figure(figsize=(10, 10))
ax = hs2_dec.PlotAll(s=2,alpha=0.2,invert=True,c='k')
ax.tick_params(axis='x', labelsize=22)
ax.tick_params(axis='y', labelsize=22)
plt.axis('equal')
```
Now we can rerun the clustering algorithm from here, using different parameters, note: The results are not automatically saved here, it has to be <br /> 
done manually. <br />
```python
C = hs2.HSClustering(hs2_dec)
C.ShapePCA(pca_ncomponents=2, pca_whiten=True);

alpha = 0.3
C.CombinedClustering(cluster_subset=nr_spikes, alpha=alpha, bandwidth=3, bin_seeding=False,
                     min_bin_freq=1, n_jobs=-1)
```

For further analysis options look [here](https://spikeinterface.readthedocs.io/en/latest/modules/index.html#widgets-tutorials)







