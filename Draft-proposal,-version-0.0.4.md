Drafts 0.0.1 - 0.0.3 have not generated much discussion, possibly because they were too abstract. Hence the current proposal, 0.0.4, which has some concrete and specific proposals for API/metadata schemas ('Metadata model'). There is also a draft for the basic model skeleton ('Object model') that these metadata would fit into, but given some minimal agreement on this point, the working group should be able to concentrate on the metadata schema. 

# Metadata Model

The actual modeling work lies in making the LIMS API, which also
serves as metadata to store in LIMS systems. There is a lot to do,
depending on how wide areas we want to cover, but here is a starting
point. The generic LIMS skeleton that this is supposed to fit into is
described elsewhere. It is important to note that the data schemas
described here are not limited to  fitting into a LIMS. They contain
data, not linked objects, and they can be used anywhere convenient.
For instance the schema describing an MX data acquisition dataset (a
Sweep) can also be used in a diffraction plan, or as input in an
experiment queue. 


I have tried to build on existing
modeling (ISPyB, the current MXCuBE LIMS API, the Sample handling
model proposed by Ed Daniel and Karl Levik, ...), and use cases from
e.g. the Global Phasing workflow experiments. I have also tried to
avoid duplicate information storage (which leads to inconsistent data
and unpredictable storage patterns), to make the models generic where
this could be done without too much complexity, and felt free to
propose tag names that fit better than the historic ones, or that
simply makes the draft easier to understand. The current draft is in
the attached spreadsheet (to allow editing), with relevant bits shown
below. Once we have more agreement on the contents we can start
tightening up the definitions and coding this in JSON schemas.

Note that the links given in the
generic model are not repeated here. Most importantly this means that
the link from the Job class to Sample is not mentioned – but it is
there. 

## MX acquisition

So far the classes
CrystallographyExperiment, Sweep, Scan, and UnitCell are worked in
detail, and there is a draft for SampleData; there will be classes
for other experiment types and other Dataset types.

### CrystallographyExperiment

This class is a type of Job; the
schema contains information and results that applies to the
experiment as a whole, regardless of the number of sweeps. The
ExperimentPlan could contain either generic Sweep records (such as
‘Characterisation’ and ‘Acquisition’) or a complete list of
Dataset metadata records, such as could be submitted to an
acquisition queue.

The target_resolution is the
resolution that the user expects and wants to measure to, and does
not have a direct relation to the detector distance.  It would be
preferable not to have to distinguish target and required resolution
etc. 


**CrystallographyExperiment** |   |  
-- | -- | -- 
_Input_: |   |  
sub_sample_id | Sample | identifier of SubSample (Crystal) within Sample
experiment_kind | str | Native, MAD, SAD, ...
experiment_strategy | str | MXPressE, GPhL_quick, ...
target_resolution | float | NB distinction between aimed and required resolution etc. ??
target_completeness | float |  
target_multiplicity | float |  
dose_budget | float |  
characterisation_strategy | str |  
recentring_strategy | str |  
snapshot_count |   |  
wedge_width | float | Input for interleaving strategy, actual scans are given explicitly 			in the sweep
experiment_plan | list | List of Dataset parameters (Scan, Centring, ...., complete or 			partial) describing experiment queue
_Output_: |   |  
measured_flux | float |  
radiation_dose | float | Total radiation dose over experiment
unit_cell | UnitCell | As determined during characterisation

### Sweep
The Sweep is a Dataset. The record is based on MX, but should work also for multi-crystal, and even SSX or XFEL. In the latter two cases a lot of additional information would be needed. The file specification has barely been sketched in, and would need additional detail even for MX.

Note that the Sweep specifies a single, continuous sweep range, with equidistant images given by image_width, and all motor positions in axis_position_start. Axis_positions_end contain the end point of the sweep, and must have at least the value for the scan_axis; sweeps changing more than  one motor (e.g.  helical scan) can be represented by adding more values to axis_positions_end. The default number of images  can be calculated from the sweep range and image_width. The actual number of images, the image numbering, and the order of acquisition (including interleaving) follows from the list of Scans.


**Sweep** |   |  
-- | -- | --
_General_: |    | 
role | Enum | E.g ‘Characterisation’, ‘Acquisition’
sub_sample_id | int | Identifier of actual crystal used in acquisition – if not given 			in the CrystallographyExperiment
annotation | str |  
_Acquisition_: |   |  
exposure_time | cloat |  
image_width | float | width of scan.
energy | float |  
transmission | % |  
_Detector_: |   |  
detector_distance | float | NB, we do NOT store resolution. The detector distance is clearly 			defined, the resolution is not.
detector_binning_mode | Enum |  
detector_roi_mode | Enum |  
beam_position | (float, float) | Position on detector, determines detector offset.
beam_size | (float, float) |  
beam_shape | Enum |  
_Scan and position_: |   |  
axis_positions_start | dict | Starting position of all axes, rotations or translations, 			including detector distance, by name.
scan_axis | Enum | Name of main scanned axis
overlap | float | Overlap between successive images. May be negative if images are 			not contiguous. Is this still necessary??
axis_positions_end | dict | Positions at end of sweep for all axes that are scanned. NB scans 			may be acquired out of order, so this determines the limits of the 			sweep, not the temporal start and end points.
num_triggers | int | Instructions for how to set up detector and acquisition – do not 			modify meaning of other parameters.
num_images_per_trigger | int | Ibid.
scans | list[Scan] | Subdivisions of sweep – NB need not be  contiguous, or in order, 			or add up to entire sweep.
_Files_: |   | Needs expansion for HDF5 and MX, and even more for e.g. SSX
prefix | str |  
run_number | int |  
path | str |  

### Scan

**Scan** |   | Subdivision of sweep
-- | -- | --
scan_position_start | float | Value of scan_axis for first image
first_image_no | int | Image number to use for first image
num_images | int |  
ordinal | int | acquisition order within experiment (not just within sweep)

### Diffraction Plan

There is no separate schema(s) for a diffraction plan. Instead you  simply make a CrystallographyExperiment record with attached Sweep records, which can be attached to the Sample specification as desired. The records for the diffraction plan can be filled in only partially, letting the beamline fill the rest from default settings. 

## Sample Specification

The connections of crystals to containers and the links to Jobs and Datasets are described under the generic model. What remains is to specify the metadata.  The different kinds of SampleHolder (used for Sample tracking) will need metadata to specify layout of the various containers (e.g. organisation of plates) and which other containers they can hold;  Samples may need data to describe attached images, and SubSamples will need metadata to connect them to holder positions and to particular sections of attached images.  

The SampleData schema describes the actual contents of a Sample. For now the data in this draft are limited to the data from the Crystal and ProteinConstruct classes from the Icebear sample shipping model v0.3.0 (https://icebear.fi/shiplink/schemadoc/?schema=https://icebear.fi/shiplink/v0_3_0/schema.json), with some minor additions. One might, if desired,  give a more detailed sample description, including concentration of the various components, cryoprotection, etc. 

The SampleData schema describes the data that would be attached to the Sample object in the model skeleton, but they apply more widely. Processing Jobs and Datasets generally do not have a direct relation to a single Sample – but still need many of the same kinds of information – so SampleData records (fully or partially filled in) could be attached to other schemas to carry this information.

### SampleData

The contents are taken from the Icebear data model (see above). The tag names are changed, to avoid using ‘Protein’ and ‘ligand’ when  this is not an accurate description of the stored data. The radiation sensitivity is added as a necessary parameter for strategy calculation that belongs in the sample description rather than the diffraction plan. As modeled here you can have a list of unit cells, to cater for situations where a given Sample might contain one of several crystal forms. If we do not want to keep this feature, we could move back to having only a single unit cell in  the data. 

**SampleData** |   |  
-- | -- | --
unit_cells | List[UnitCell] | List of possible unit cells
radiation_sensitivity | float | Radiation sensitivity relative to standard crystal
molecule_name | str | Human-readable name of main molecule/complex (was ‘protein’)
molecule_acronym | str | Short code used to identify molecule for safety purposes
construct_name | str | Human-readable name of molecular construct
sequences | List[str] | The DNA or protein sequences of the construct.
components | List[str] | other components used in the Sample liquid (e.g. binders, 			substrates, metal ions, additives, ...)

### Unit Cell

The UnitCell is a standard data structure. We use space group names instead of space group numbers, to allow users to specify non-standard settings. The crystal_classes is a list of arithmetic crystal class names (see https://onlinelibrary.wiley.com/iucr/itc/Cb/ch1o4v0001/), that describe essentially the combination  of point group and Bravais lattice, disregarding the location of screw axes or glide planes. The list of crystal class names serves to specify partial or ambiguous symmetry information.

**UnitCell** |   |  
-- | -- | --
a | float |  
b | float |  
c | float |  
alpha | float |  
beta | float |  
gamma | float |  
space_group_name | Enum | Space group name (unlike the SG number, this supports non-standard 			settings)
crystal_classes | List[str] | Arithmetic crystal class names; to specify partial information or 			ambiguous symmetry


# Object Model

## Introduction

This document shows the basic skeleton of the generic kind of LIMS model that the API/metadata are supposed to latch on to. This model is not the main purpose of the working group,  and the implementation in actual LIMS systems may be quite different from this. But you cannot sensibly plan an API or a series of metadata without at least some general idea of the kind of slots available for your data to fit into. In practice there will be all kinds of different data structures modeled for specific kinds of data. But all of these can be seen as belonging to only three different kinds of ‘thing’:

![image](https://github.com/rhfogh/mxlims_data_model/assets/9820176/c80c55b9-b864-479d-8caa-0d7d5e170137)

**Overview diagram of the generic LIMS model**

The Sample slot covers crystals, pucks, plates, pins and grids, etc.. The Job slot covers both actual experiments and calculations, which both produce Datasets. And Datasets can be any heterogeneous collection of data files that are considered, and addressed as a unit. Each slot has a `parameters` field for structured metadata, and a`type` slot that  distinguishes between e.g. plates and grids, MX measurements, XRF spectra, and calculations, rotation data and mesh scans, and that allows you to validate the data you attach.

These are ‘things’ that need to be identified and tracked (hence the UUID),  For e.g. a Unit Cell, you do not need to know whether two records point to the ‘same’ unit cell – you just compare the values.  But for a Dataset you need to be able to connect it back to specific samples, experiments and calculations. These three ‘things’, with the links between them, allow you to track the provenance of all your data through the calculations that produced it, the experiments that measured it, and to the samples that it was derived from. Another way of looking at this is to think of a MongoDB storage.  Most of the information is stored as values in JSON data structures, but there are a few objects that have to appear in actual database tables, with links and foreign keys, to connect the data together. 

## Details

If you are mainly interested in the API/metadata it is probably enough to read the introduction and skip the rest of this section. But here is the detailed working out of the model, as justified by the use cases in the next subsection

![image](https://github.com/rhfogh/mxlims_data_model/assets/9820176/57556a02-fe6f-4770-b152-feeefb297bae)

**Detail diagram of generic LIMS model**

This diagram shows the underlying LIMS model, with the attributes and links necessary to connect the data – and that must one way or the other be dealt with in the LIMS. The detailed modeling will be handled in the API/metadata, which is dealt with in another document. The ‘type’ field determines which metadata can be attached to each object. The ‘parameters’ fields hold structured metadata, which will include a field for site- or program-specific data. Each Job has a one-to-many link to output Datasets, and a many-to-many link (transmitted via the JobInput class) to different kinds of input Datasets. The Sample, SubSample and SampleHolder are discussed in more detail below; the Sample Holder is only necessary for sample tracking. The ADMINISTRATION’ box is a placeholder for things like sessions, projects, users, and access permissions, which are not part of the model shown here, but which will require some minimum interaction in the API in order to define access permission on newly created objects.

It will be noted that the entire model requires only a few database tables, with dictionaries for metadata, and that there is no requirement (so far) for supporting object IDs / crosslinks within the metadata. In a point raised by Dectris, it would be possible if desired to add an extra table for tags, that would allow grouping Datasets (through shared tags) and connecting metadata to the groups. 

The metadata structure would use the same data schemas as the API. The structured data that could be attached to an object would be determined by its ‘type’ field, but the schemas could be used in a number of different contexts.  For instance, a UnitCell data structure could be used in whatever context required unit cell data. To simplify the modeling we would use the same schema to specify input parameters and to store with the actual result, so that a  diffraction plan or processing plan would use the same schema as the experiment or processing job. In a more complex example, the schema specifying a diffraction Sweep could serve both in the diffraction plan, in passing information to the acquisition queue, and in describing the result Dataset. 

### Job class
Depending on the type, the Job could specify either an actual experiment, or a processing job or calculation. Since a Job (or experiment) can have multiple input and output data sets, the Job, rather than the Dataset,  is the natural unit for the user to look at in overviews. The Job can have links to multiple input Datasets, with the type of the link specified by the JobInput.role, allowing you to distinguish e.g. between calculation input and reference data. 

### Dataset class
A Dataset could be produced either by an experiment or a processing job (or an ‘import job’, if desired) and could be of any type, as specified by the `type` field. The `role` serves to distinguish  between different outputs of the same type from as single source, e.g. between characterisation and acquisition sweep data from the same experiment.  The Dataset points to the files with the actual data, in a manner which would depend on the type and using information stored as part of the metadata. The same data could be stored in a number of complex ways, e.g.  as individual images, as a single multi-image files, or as part of a larger HDF5 data structure, and the file specification will have to support any of these, including specifying subsets of larger data structures. 

The (optional)  ‘source’ link leads from the Dataset to the Job that created it, for tracking purposes. The ‘derived_from’ link provides an alternative provenance. It may be that the input to a calculation uses only part of a Dataset, e.g. after filtering out unwanted images. It may also be that you need to attach parameters to calculation input that belong neither to the Dataset as such, not to the calculation, but to the combination of the two, e.g. a weight parameter. In either case you can create a duplicate Dataset record with the data contents and parameters you need, and use the derived_from link for provenance tracking. In general one would not duplicate the actual data files, but only the Dataset record pointing to them.

### JobInput class

The JobInput class is necessary to support a many-to-many link between Jobs and Datasets. The `role` attribute describes only the role of the dataset within the Job, e.g. ‘reference’ would mean that this particular dataset was used as reference data within the job. The `role` type has been left as `str` rather than `Enum` for now, in case it prove difficult to model all the roles that might be needed by various processing programs. If we want to make the Job.inputs links ordered (i.e. lists instead of sets) we could add an `ordinal` attribute to JobInput. 

### Sample handling
The area of Samples requires some explanation. The SampleHolder is something that (recursively) contains Samples, e.g. a Dewar, puck or plate. These serve only for sample tracking. A SubSample, on the other hand, is the diffracting matter that you are using to acquire a single Dataset – in most cases we could also have called it ‘Crystal’.  A Sample, finally, is a sample holder that is associated with a given preparation and sample composition, and that directly contains crystals (SubSamples). A Sample could be a drop, a loop on a pin, or a grid or other SSX sample holder. The model needs to deal with both Samples and SubSamples because Samples (e.g. for SSX) can contain a great number of SubSamples, possibly in random locations, and because the SubSamples may only be identified during the experiment, e.g. by grid scan. An experiment is performed on  only one Sample, but may apply to either a single crystal or multiple crystals within it. To deal with these situation we are putting the SampleData (macromolecule, ligands, unit cells, ...) inside the Sample and linking the Sample to the Job. SubSamples are identified by the Sample they are part of and a sub_sample_id. Jobs have an optional sub_sample_id for the (common) case where an experiment only applies to a single crystal. Experimental Datasets can be connected to SubSamples via the Job-Sample link and a sub_sample_id in the Dataset parameters. Processing Jobs and processed Datasets should not have direct link to a Sample object, since they quire frequently do not arise from a single Sample. To provide sample information to processing jobs, e.g. protein, ligands, unit cells, we would instead put SampleData as part of the Job and Dataset metadata. 

## Use case examples

Examples of model use for the use cases in the discussion (see https://github.com/rhfogh/mxlims_data_model/discussions/8). Note that the `type` and `role` values have been chosen to be illustrative, and are not intended as the final values to use. The number of `Characterisation` and `Centring` Datasets will vary between actual experiments, so  this is just an example. 

### Use case 1 – Single-sweep MX acquisition

Simple single-sweep data acquisition. ‘Images’ is the role name to use in the JobInput class.

ID | type | role | sourceID | inputIDs
-- | -- | -- | -- | --
1 | MXexperiment |   |   |  
2 | MeshScan | Centring | 1 |  
3 | LineScan | Centring | 1 |  
4 | LineScan | Centring | 1 |  
5 | Sweep | Characterisation | 1 |  
5 | Sweep | Acquisition | 1 |  
6 | MXprocessing | - | - | Images:(5,)
7 | MXreflections | ResultAniso | 6 |  

### Use case 2 – Multi-sweep or multi-crystal MX acquisition

For a single-crystal, multi-sweep experiment you would need a sub_sample_id at the Job level, but not for the individual Sweeps. In the multi-crystal case the crystals would have to be from the same Sample; with sub_sample_id on the individual sweeps. Note that this case would appear in viewers as a single experiment record, with a single processing result.

ID | type | role | sourceID | inputIDs | crystalID
-- | -- | -- | -- | -- | --
1 | MXexperiment |   |   |   |  
2 | MeshScan | Centring | 1 |   |  
3 | LineScan | Centring | 1 |   |  
4 | LineScan | Centring | 1 |   |  
5 | Sweep | Characterisation | 1 |   |  
6 | MeshScan | Centring | 1 |   |  
7 | LineScan | Centring | 1 |   |  
8 | LineScan | Centring | 1 |   |  
9 | Sweep | Acquisition | 1 |   |  
10 | MeshScan | Centring | 1 |   |  
11 | LineScan | Centring | 1 |   |  
12 | LineScan | Centring | 1 |   |  
13 | Sweep | Acquisition | 1 |   |  
14 | MXprocessing | - | - | Images:(9,13) |  
15 | MXreflections | ResultAniso | 14 |   |  

### Use case 3 – interleaved multi-wavelength acquisition
The experiments have separate Datasets and separate reflection files for the two wavelengths. As shown, the interleaved acquisition has been organised with one Dataset for each wavelength. This would be the recommended approach; the metadata would then hold the information on how the images had been grouped into scans, and in which order the scans had been acquired. Alternatively the results could be organised with a Dataset for each wedge. The same situation would apply to inverse-beam acquisition. 

Class | ID | type | role | sourceID | inputIDs | Comment
-- | -- | -- | -- | -- | -- | --
Job | 1 | MXexperiment |   |   |   |  
Dataset | 2 | MeshScan | Centring | 1 |   |  
Dataset | 3 | LineScan | Centring | 1 |   |  
Dataset | 4 | LineScan | Centring | 1 |   |  
Dataset | 5 | Sweep | Characterisation | 1 |   |  
Dataset | 6 | Sweep | Acquisition | 1 |   | Wavelength A
Dataset | 7 | Sweep | Acquisition | 1 |   | Wavelength B
Job | 8 | MXprocessing | - | - | Images:(6, 					7) |  
Dataset | 9 | MXreflections | ResultAniso | 8 |   | Wavelength A
Dataset | 10 | MXreflections | ResultAniso | 8 |   | Wavelength B

### Use case 4 – SSX-type experiments

We are not supporting SSX from the beginning, but this example shows an important use case, of how to handle multi-experiment and multi-sample processing, and how to select subsets of data. Datasets 5 and 6, that are used for processing, contain the complete set of metadata and pointers to the actual data files. The derived_from links would not be needed to access the necessary metadata, but serve for provenance tracking only. In general the actual data files would not be copied; the new Datasets would point to the same files, but might specify only a subset of the original data, e.g. selecting a subset of grid positions. This mechanism would also allow the addition of metadata (possibly program-specific) that could not be put into the original Dataset, since they would apply to a specific processing only. 

Class | ID | type | role | sourceID | inputIDs | sampleID | derivedFrom
-- | -- | -- | -- | -- | -- | -- | --
Job | 1 | SSXexperiment |   |   |   | Sample A |  
Dataset | 2 | MultiCrystalImage | Acquisition | 1 |   |   |  
Job | 3 | SSXexperiment |   |   |   | Sample B |  
Dataset | 4 | MultiCrystalImage | Acquisition | 3 |   |   |  
Dataset | 5 | MultiCrystalImage | Acquisition |   |   |   | 2
Dataset | 6 | MultiCrystalImage | Acquisition |   |   |   | 4
Job | 7 | SSXprocessing | - | - | Images:(5, 6) |   |  
Dataset | 8 | MXreflections | ResultAniso | 7 |   |   |  

### Use case 5 – complex processing

This example shows the features available for more complex processing, groped togetehr in a single example. Processing job 200 works on data from experiment 203 and 207, but uses a derived Dataset for one of the sweeps, possibly to exclude some image ranges, or to add some program-specific metadata parameter. In addition to the images, the processing job takes a reference MTZ file as input, and produces more than one output Dataset. Since the processing uses data from more than one experiment it is not associated with a single Sample. Sample data (macromolecule, ligands, expected unit cell, etc.) will instead be put into the input_parameters of Job 209, as a SampleData record. 

Class | ID | type | role | sourceID | inputIDs | derivedFrom
-- | -- | -- | -- | -- | -- | --
Dataset | 82 | MXreflections | ResultAniso | 81 |   |  
Job | 203 | MXexperiment |   |   |   |  
Dataset | 204 | Sweep | Acquisition | 203 |   |  
Dataset | 205 | Sweep | Acquisition | 203 |   |  
Dataset | 206 | Sweep | Acquisition |   |   | 205
Job | 207 | MXExperiment |   |   |   |  
Dataset | 208 | Sweep | Acqusition | 207 |   |  
  |   |   |   |   |   |  
Job | 209 | MXprocessing | - | - | Images:(204,206, 208) Reference:( 82,) |  
Dataset | 210 | MXreflections | ResultAniso | 207 |   |  
Dataset | 211 | MXreflections | ResultIso | 207 |   |  
  |   |   |   |   |   |  
  |   |   |   |   |   |  
  |   |   |   | job_ID | dataset_ID | role
JobInput |   |   |   | 209 | 82 | Reference
JobInput |   |   |   | 209 | 204 | Images
JobInput |   |   |   | 209 | 206 | Images
JobInput |   |   |   | 209 | 208 | Images
