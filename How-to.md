# How to eliminate spikes that are actually spikes on another nerve

# How to automate `pruneSpikes`

Spike pruning can be automated used `PostPredictAction`s

For example, to eliminate `PD` spikes from `lvn`, use:

```matlab
self.PostPredictAction = crabsort.postPredictAction('lvn',@self.pruneSpikes,{'pdn/PD',2e-2})
```