# Privacy-Preserving Face Recognition via DWT and Secret Key Permutation

Nehal Aggarwal and Pranjay Kapoor  
Netaji Subhas University of Technology, New Delhi

Can ArcFace still match two photographs after we scramble the visible features of each face? We built a prototype that transforms a face before verification. It also supports a separate restoration step for a user with the same key.

![A face shown in its original form, after transformation, and after restoration with two different keys](outputs/dwt_face_01.png)

In this example the transformed image has a structural similarity index (SSIM) of 0.0018 relative to the original. Restoration with the matching key gives 0.8409. A different key gives 0.0079. The images above come from a separate demonstration, outside the pair evaluation.

## Results on Labeled Faces in the Wild

The [original evaluation log](outputs/lfw_results.txt) records three configurations using the same ArcFace model.

| Input to ArcFace | Verification accuracy | Mean SSIM to original |
| --- | ---: | ---: |
| Original photograph | 93.95% | 1.0000 |
| Local block DCT with added noise | 62.65% | 0.1628 |
| One-level Haar DWT with keyed permutation | 55.47% | 0.0127 |

Our wavelet transform reduced mean SSIM by **92.2%** compared with the local DCT method. Verification accuracy fell by **7.18 percentage points**. SSIM measures the similarity of visible image structure. It cannot establish how likely someone is to identify a person.

The evaluator selects its threshold on the same pairs it scores. Image metrics use the first photograph of each pair. The 6,000-row [pair list](pairs.csv) contains 7,701 distinct photographs, of which 4,564 occur in that position. The logs do not preserve individual scores or skipped rows.

### Additional experiments

The [extended comparison](outputs/lfw_results_full.txt) includes four wavelet configurations. Two-level Haar recorded 55.98% accuracy with mean SSIM of 0.0203. One-level Haar recorded 55.47% with mean SSIM of 0.0127.

A [separate upsampled DCT experiment](outputs/dctdp_faithful_results.txt) recorded 50.13% accuracy and mean SSIM of 0.0523. The one-level Haar result in the first table has higher accuracy and lower SSIM than this run. The DCT experiment used different preprocessing and noise settings, so these figures describe separate experiments.

The project report also describes 84.67% accuracy after fine-tuning. The training split, model weights and individual scores needed to reproduce that figure are absent from this snapshot.

## How it works

1. Resize each portrait to 112 × 112 pixels. Apply a Haar discrete wavelet transform (DWT) to each color channel.
2. Reorder the coefficients within the approximation band and each of the three detail bands using a key. Invert the transform to produce a three-channel image.
3. Compute ArcFace embeddings of the two transformed images and compare them using cosine similarity.
4. For the separate restoration demonstration, reverse the coefficient ordering with the same key and reconstruct a portrait. Conversion to eight-bit pixels can introduce small differences.

The local DCT comparison draws on [Ji et al., ECCV 2022](https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136720471.pdf). Their recognizer trains directly on 189 frequency channels and learns how to allocate privacy budgets. Our comparator reconstructs a three-channel image for an existing recognizer. The table above compares implementations in this repository.

The key controls a repeatable permutation. The original logs use the label “Revocable” for DWT configurations. The prototype does not manage enrollment records or test whether a service rejects a superseded record. The experiments establish neither encryption nor a formal privacy guarantee.

## Run the image demonstrations

Download the source from **Code → Download ZIP** and extract it, or clone the repository. Open a terminal in the folder containing this README. Use a Python environment with the packages in [requirements.txt](requirements.txt).

```bash
python -m pip install -r requirements.txt
```

Create a local folder named `test_images` and add a few JPG or PNG portraits you have permission to process. Run the desired script from the repository root. The scripts write to `outputs/` and may overwrite saved examples. Keep a separate copy of the original outputs if you need to compare runs.

| Command | Experiment |
| --- | --- |
| `python originals/dwt_permutation.py` | Transform images and compare both restoration examples |
| `python originals/baseline_dctdp.py` | Run the original local DCT comparison |
| `python dwt_permutation_fixed.py` | Compare wavelet variants and transform depths |
| `python baseline_dctdp_fixed.py` | Compare three DCT variants and prepare a local sensitivity map |
| `python energy_budgeting.py` | Sweep fixed band selections and plot the resulting SSIM |

## Run the verification experiments

The repository includes the pair list and saved outputs. Supply the corresponding LFW images and model files separately. The paths below follow the supplied scripts. Each image directory should contain the individual subject folders.

| Script | Image directory | Model or additional input |
| --- | --- | --- |
| `originals/evaluate_lfw.py` | `lfw-deepfunneled/` | `~/.insightface/models/buffalo_l/w600k_r50.onnx` |
| `evaluate_lfw_fixed.py` | `lfw-deepfunneled/lfw-deepfunneled/` | `w600k_r50_dwt_finetuned.onnx` in the project root |
| `dctdp_faithful.py` | `lfw-deepfunneled/lfw-deepfunneled/` | The original ArcFace model and `sensitivity_map_lfw.npy` |

Adjust `LFW_DIR` in the selected script if your extraction created a different folder structure. The original evaluator expects the ArcFace file to be present before it runs.

```bash
python originals/evaluate_lfw.py
```

The extended evaluator currently enables four DWT configurations. Its saved eight-row log includes additional configurations. Running the current defaults will overwrite that log and will not recreate the full table. To run the separate upsampled DCT experiment, use `python dctdp_faithful.py --compute-sensitivity` followed by `python dctdp_faithful.py --evaluate`.

## Project history

This release preserves the scripts, pair list, dependencies and recorded outputs from [the original project at revision e1d662e](https://github.com/NehalAgg/privacy-preserving-face-recognition/tree/e1d662e529078b4d3a74354ca85ea3234d68dd22). The README and Git ignore rules have been updated for this release.

## References

- Ji et al. [Privacy-Preserving Face Recognition with Learnable Privacy Budgets in Frequency Domain](https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136720471.pdf), ECCV 2022. [Original implementation](https://github.com/Tencent/TFace/tree/master/recognition/tasks/dctdp)
- Deng et al. *ArcFace. Additive Angular Margin Loss for Deep Face Recognition*, CVPR 2019.
- Huang et al. *Labeled Faces in the Wild. A Database for Studying Face Recognition in Unconstrained Environments*, University of Massachusetts Amherst, 2007.

## License

MIT License — free to use for academic purposes.
