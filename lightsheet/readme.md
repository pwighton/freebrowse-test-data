Provenance:

- `lightsheet-sample1.nii.gz`: A subregion of `sub-MITU01_ses-20211020h18m48s11_sample-98_stain-YO_run-1_chunk-3_SPIM` from [this dandi dataset](https://dandiarchive.org/dandiset/000108/).
  - Created by loading [this subregion in freebrowse](https://freesurfer.github.io/freebrowse/?zarr=https%3A%2F%2Fdandiarchive.s3.amazonaws.com%2Fzarr%2Fc915b703-ac97-4665-b411-bb3c7459c86a&region=33700:35813,0:2048,896:1128&cmap=Gray) and saving the resulting volume as a nifti
  - The saved volume was conveted to uchar to using `mri_convert` to reduce it's size below github's 100Mb maximum
