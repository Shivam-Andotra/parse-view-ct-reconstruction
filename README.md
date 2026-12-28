# Sparse-View CT Reconstruction

A comparison of three ways to rebuild a CT image from only 20, 40 or 60 X-ray views:

- **FBP:** filtered back-projection, the classical method
- **TV-PDHG:** iterative reconstruction with total variation, solved with the primal-dual hybrid gradient algorithm
- **FBPConvNet:** a U-Net that cleans up the FBP image ([Jin et al., 2017](https://doi.org/10.1109/TIP.2017.2713099))

The main question is what happens when the test data no longer look like the training data.

## Results

PSNR in dB / SSIM. The network was trained only on 40-view phantom data at normal dose.

| Condition | FBP | TV-PDHG | FBPConvNet |
|---|---|---|---|
| Phantoms, 20 views | 25.99 / 0.525 | 31.40 / **0.935** | **31.45** / 0.896 |
| Phantoms, 40 views | 29.09 / 0.731 | 33.59 / 0.949 | **36.10 / 0.974** |
| Phantoms, 60 views | 29.83 / 0.825 | 34.71 / 0.965 | **36.73 / 0.978** |
| Phantoms, 40 views, 10x lower dose | 24.55 / 0.453 | **28.73 / 0.897** | 27.49 / 0.817 |
| Real CT slice, 40 views | 31.59 / 0.806 | **32.62 / 0.892** | 32.56 / 0.885 |
| Real CT slice, 40 views, 10x lower dose | 23.68 / 0.468 | **30.51 / 0.850** | 23.97 / 0.565 |

The network wins on data like its training set. At low dose it falls behind TV, and on the real slice it ends up almost as poor as FBP. It also keeps only 56% of the contrast of small lesions at 40 views (TV keeps 72%), even though its PSNR is higher.

## How it was tested

- The forward projector is a sparse matrix in PyTorch. It matches scikit-image to within 6 parts per million and passes an adjoint test.
- Projections are simulated at twice the reconstruction resolution with Poisson noise, so the methods are not tested on data made by the same model they invert.
- The network was trained on 4,000 phantoms and tested on 100 new ones.
- The TV weight was tuned separately for each condition, on phantoms that are not in the test set.

## Running it

Open `sparse_view_ct_reconstruction.ipynb` in Google Colab, choose a GPU runtime and run all cells. No dataset download is needed.

## Limitations

- 2D parallel-beam geometry at 128 x 128 pixels, which is much simpler than a clinical scanner.
- The network was trained on synthetic phantoms only, with one random seed.
- Only one real CT slice was tested. Testing on real chest CT from LoDoPaB-CT is the next step.

## Author

Shivam Andotra
