## Milestones of the NIAK project

Some fonts convention :
Normal - plans for future work
_Italics - currently being worked on_
`Fixed width - work is completed`

----
=Milestone 0.1 : Creation of the project=
  # `Stubs of the main pages of the wiki`.
  # `A tentative road map`.
  # `The demo database in minc and nifti format`.
  # `Anonymize demo data`.

----
=Milestone 0.2 : Core functions=
  # `Reader/writer in minc and nifti format`.
  # `Master script for "global" variables`.
  # `Generic script for setting up default values in arguments`.

----
=Milestone 0.3 : The pipeline system=

  # `At least one or two bricks with demo`.
  # `The pipeline system`.
  # `Test of the pipeline on a cluster`.
  # `Complete the wiki page on bricks`.
  # `Complete the wiki page on pipeline`.

----
=Milestone 0.4 : The fMRI preprocessing pipeline=

  # `Brick for coregistration between T1 and T2 images`.
  # `Brick for within-session motion correction of fMRI data`.
  # `Brick for within and between-session motion correction of fMRI data`.
  # `Brick for spatial normalization, segmentation of WM/GM/CSF, etc`.
  # `A pipeline template for fMRI pre-processing`.

----
=Milestone 0.5 : The ICA pipeline=

  # `Brick for individual ICA`
  # `Brick for independent component selection based on spatial priors`
  # `Brick for component suppression`
  # `New pipeline template : CORSICA`
  # `Add a "physiological-noise correction" option in the 'pre-processing' brick.`
  # `Demos & test for new bricks and the new pipeline.`

----
=Milestone 0.6 : Integration of PSOM=

  # `Migration from the NIAK to the PSOM pipeline system`.
  # `Improvement of the fMRI preprocessing pipeline`.
    # Add regression of motion parameters
    # Add manual selection of ICA components
    # Add global average regression
    # Add white matter average regression
  # `Publication of a PSOM paper`.

----
=Milestone 0.7 : The region growing pipeline=
  # `Add the region-growing pipeline`
  # `Add a grabber for the results of the preprocessing`
  # `Add documentation`
  # `Add a template`
  # `Add the connectome pipeline`

----
=Milestone 0.8-0.12 : Add pipelines=
  # `The bootstrap analysis of stable clusters (BASC) pipeline`.
  # `The BASC for finite impulse responses (FIR) pipeline`.
  # `The general linear model for connectomes (GLM-connectome) pipeline`.
  # `The general linear model for finite impulse response (GLM-FIR) pipeline`.
  # `Add a bunch of tests`

----
=Misc Work-In-Progress=


==Documentation==
  # `"user's guide" on the BIC wiki`
  # `"developper's guide" on the google code wiki`
  # `Demo data`

==General linear model pipeline==
  # `Integration of the fMRIstat tools to the NIAK project`
  # `Bricks for GLM level 1`
  # `Bricks for GLM level 2`
  # _Bricks for extracting cluster size, aal labels & peak voxel information from a volume_
  # _New pipeline template : linear model._
  # _Demos & test for new bricks and the new pipeline._

==Multi-format and multi-platform issues ==

  # _Support of NIFTI and ANALYZE file formats_
  # _Simplify the dependencies of the pipeline as much as possible_
  # Make tests under windows and linux distributions other than Ubuntu

==Improvements of the preprocessing==
  # `Add correction of field homogeneity based on a field map`
  # Add the coregistration/averaging of multiple T1

==Quality control for preprocessing==
  # Add png summaries of individual/group QC
  # Generate an html template for individual QC
  