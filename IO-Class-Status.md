# 0.4.0 API Change IO Class Status

With the 0.4.0, major, backwards-incompatible API changes are taking place.  Most IO classes will need to be modified to work with the new API.  Changes are being done incrementally.  Once all IO classes are working with an API change, the next change will be implemented.  This page is to keep track of which IO classes are currently working so their maintainers can port them to the new API.  

When you change your IO class to work with the new API, please change its status here.  Also, please make sure you re-enable your IO class in `neo.io.__init__.py`.  If you see that all the IO classes are working, please ping the mailing list to let us know to make the next change.

## Current API Change

* `neo.core.Event` was removed and `neo.core.EventArray` was renamed to `neo.core.Event`.  Please use a length-1 `neo.core.EventArray` where you previously used a `neo.core.Event`.  Please rename all cases of `EventArray` to `Event` and `segment.eventarrays` to `segment.events`.  Please make sure all existing instances of `segment.events` work properly.
* `neo.core.Epoch` was removed and `neo.core.EpochArray` was renamed to `neo.core.Epoch`.  Please use a length-1 `neo.core.EpochArray` where you previously used a `neo.core.Epoch`.  Please rename all cases of `EpochArray` to `Epoch` and `segment.epocharrays` to `segment.epochs`.  Please make sure all existing instances of `segment.epochs` work properly.
* `neo.core.Spike` was removed.  Please use a length-1 `neo.core.SpikeTrain` where you previously used a `neo.core.Spike`.  Please also convert all cases of `segment.spikes` and `unit.spikes` to `segment.spiketrains` and `unit.spiketrains`.

## IO Classes

This is the porting status of all IO classes.  Please check yours when it is fixed.

- [X] AlphaOmegaIO,
- [X] AsciiSignalIO,
- [X] AsciiSpikeTrainIO,
- [X] AxonIO,
- [X] BlackrockIO,
- [X] BrainVisionIO,
- [X] BrainwareDamIO,
- [X] BrainwareF32IO,
- [X] BrainwareSrcIO,
- [X] ElanIO,
- [ ] ElphyIO,
- [X] ExampleIO,
- [X] KlustaKwikIO,
- [X] MicromedIO,
- [x] NeoHdf5IO,
- [x] NeoMatlabIO,
- [X] NeuroExplorerIO,
- [X] NeuroScopeIO,
- [ ] NeuroshareIO,
- [X] PickleIO,
- [X] PlexonIO,
- [X] PyNNNumpyIO,
- [X] PyNNTextIO,
- [X] RawBinarySignalIO,
- [X] Spike2IO,
- [X] StimfitIO,
- [X] TdtIO,
- [X] WinEdrIO,
- [X] WinWcpIO
