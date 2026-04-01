# Predict Temporal Samples

This folder contains a lightweight sample subset of the Predict Temporal Crack Segmentation dataset.

Summary:

- Total original samples: `1356`
- Included sample pairs here: `16`
- Selection strategy: uniform coverage across the full index range
- Approximate payload size: `~97 MB`

Data format:

- `images/*.npy`: input tensors with `16` time steps covering `0-15`
- `targets/*.npy`: output tensors with `4` time steps covering `16-19`
- Original shapes from the source metadata:
  - input: `(16, H, W, C)`
  - output: `(4, H, W, 1)`

The filenames preserve the original zero-padded sample indices so downstream users can map each sample back to the full dataset numbering.
