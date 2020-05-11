
## First steps

### Prepare your data

For each experiment you want to analyze as a whole, put all .abf/.smr files in one folder. Crabsort will produce an error if you have files with different numbers or names of channels. So, if you changed the protocol halfway through, put those files in another folder to analyze separately. If you’re not sure if all your ABF files are in the same format, run crabsort.convert2crabFormat in the directory. This will convert all ABF files into MATLAB-compatible .crab files (these are simply .mat files) and will also “harmonize” all files by making sure you have the same # of channels, etc. 

### Launch crabsort

In the MATLAB command window, type `crabsort` – this will open the program. 

### Load data
Click on "select data file" and load the first .abf file you want to work on. I usually start with some file in the middle of a baseline recording. Crabsort will now check that all the .abf/.smr files in your folder are compatible. 

### Channel information
Once you load thee file, you should get a window that looks similar to this. Hide any channels you don't want to look at or analyze spikes for. You can show hidden channels again by checking the channel under the "channels" dropdown menu

![](https://user-images.githubusercontent.com/25936954/81570304-65b0e980-936e-11ea-9559-2ef9fcae11ee.png)

On the top left of each channel, if you hover over the area there are a bunch of options. The zoom options are most commonly used. Click on either the + or - to change the x-scale. (whenever you change the scale, you need to click on the magnifying glass again (so it’s not blue anymore) before you can do anything else) Change your x-scale so you can see a few cycles, or enough to get an idea of whether you are capturing all the spikes you want to ID. You can also click on the top menu “view” bar and select “full trace” to see the whole file.

![](https://user-images.githubusercontent.com/25936954/81573226-313f2c80-9372-11ea-96d9-0da81e36a63a.png)

Now label the channels. For example, this is an lvn. 

![](https://user-images.githubusercontent.com/25936954/81573987-36e94200-9373-11ea-96aa-10e6f9d09e8e.png)

Once you label the channel, and sort spikes for that channel, this is permanent and labels it for all files in the folder. If you make a mistake, go to the folder containing spikes (see below for where it is) and delete the crabsort.common file, then start again. Because this can mess everything up, it’s usually best to label all the channels right away, so you don’t need to go back later
* If you need to, you can customize channel names and the cells on different nerves in the preference file. Type “edit pref” into MATLAB to check out the things you can change. If you make edits, go to crabsort>tools>reload Preferences to load the new prefs.   


## Manually sorting spikes

### Ignoring artifacts in a file

### Detecting spikes
Choose whether you want to find +ve or -ve spikes on this channel, depending on the recording quality/relative amplitudes. Click the button to toggle between them. 

Click “Find spikes…” – a new dialogue box will pop up with spike detection options. Play around with these (particularly the spike prominence slider), until you’ve selected all the spikes you need. It will be best to err on the side of selecting more spikes than too few. “Putative spikes” are marked with magenta circles.

![](https://user-images.githubusercontent.com/25936954/81575100-a1e74880-9374-11ea-9a25-8b022f63453e.png) 

### Sorting spikes
Close the Spike detection parameters window. The magenta circles should now turn to green circles. Now click on the dropdown menu in the dimensionality reduction box:  There are some choices for how to cluster your spikes

![](https://user-images.githubusercontent.com/25936954/81575552-2a65e900-9375-11ea-85f2-5bbde894f96e.png)

* AmplitudeShapePCA – PCA, but it prioritizes the amplitude of spikes as one of the principle components. Use this one if you want PCA and your spikes are of distinctly different heights. 
* PCA – usually the best choice for extracellular data. Quickest clustering method. (for this example, I used PCA)
* Pass – use only for channels in which you are SURE all spikes are real, and only one unit on the channel (e.g. a really clean pdn or intracellular data). Use this if you plan to assign all putative spikes to a single neuron
* SpikePeakValue – sorts based on spike amplitude alone
* tSNE – alternate clustering method that maximizes distance between clusters. Can be more accurate than PCA, takes more computational power and more time to run.  
* uMAP – the most poweful dimensionality reduction algo out there. You will need an external toolbox (https://github.com/sg-s/umap-matlab-wrapper) for this to work

Now, In the Cluster & Sort box, select “Manual Cluster” from the dropdown menu.  (If you used the “Pass” clustering method, you should click “AllToNeuron” and you’re done with spike sorting)

A new dialogue box will appear with a scatterplot of all the spikes, clustered in some way. Each dot is one spike. You can click on any dot, and a thin red line in the trace plot will indicate which spike that dot corresponds to. (You can change the size of this “context window” in the pref file if it is too zoomed in/out for you, I prefer 0.5s). If you click on the dropdown menu, you can assign this spike to any of the neurons on the nerve, or as noise. (in the spike I have highlighted here, it’s noise because it is just a reverberation near the LP spike). 

![](https://user-images.githubusercontent.com/25936954/81576338-22f30f80-9376-11ea-9ed1-53335c289730.png)

Click around a bunch in any given cluster. If all the spikes in one cluster seem to be consistent, then you can label them all as a group by clicking on the neuron name (or 'Noise') in the dropdown menu. The whole background of the box will then become colored. This lets you know you can now draw a circle around the spikes you want to attribute to a category. 

![](https://user-images.githubusercontent.com/25936954/81576776-a90f5600-9376-11ea-866e-c7b7b54123c8.png)

The dots will now all turn a color, indicating that they are categorized. Continue for all the clusters you want to ID. Any dots you don’t categorize will be automatically set as noise (so you don’t need to do 100%). 

![](https://user-images.githubusercontent.com/25936954/81577045-fd1a3a80-9376-11ea-9506-186408baa930.png)

Close the clustering window. 


### Spike verification and cleanup

## The Neural network

### Training a new neural network

### Switching to a new file

### Making predictions 

