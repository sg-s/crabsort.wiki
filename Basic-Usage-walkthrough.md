
## First steps


@MaraRue: to upload images:

1. Go here: https://github.com/sg-s/crabsort/issues/1
2. Drag image onto text field
3. copy the link
4. paste it here in format (see below)

![](https://user-images.githubusercontent.com/6005346/36075988-5bd2f6fe-0f24-11e8-9703-76b5c46ff341.gif)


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
![](https://ibb.co/McxpFXp)


## Manually sorting spikes

### Ignoring artifacts in a file

### Detecting spikes


### Sorting spikes

### Spike verification and cleanup

## The Neural network

### Training a new neural network

### Switching to a new file

### Making predictions 

