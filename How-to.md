# How to eliminate spikes that are actually spikes on another nerve

Use `pruneSpikes`

Example usage:

```
self.pruneSpikes('pdn/PD',2e-2)
```

# How to automate `pruneSpikes`

Spike pruning can be automated using `PostPredictAction`s

For example, to eliminate `PD` spikes from `lvn`, use:

```matlab
self.PostPredictAction = crabsort.postPredictAction('lvn',@self.pruneSpikes,{'pdn/PD',2e-2})
```