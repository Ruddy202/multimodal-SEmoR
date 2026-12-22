# Multimodal Speech Emotion Recognition Using Modality-Specific Self-Supervised Frameworks

Rutherford Agbeshi Patamia, Paulo E. Santos, Kingsley Nketia Acheampong, Favour Ekong, Kwabena Sarpong, and She Kun

**Published paper:** [IEEE SMC 2023](https://doi.org/10.1109/SMC53992.2023.10394418) · [arXiv preprint](https://arxiv.org/abs/2312.01568)

*2023 IEEE International Conference on Systems, Man, and Cybernetics (SMC)*, pp. 4134–4141 (published online 29 January 2024). [DOI: 10.1109/SMC53992.2023.10394418](https://doi.org/10.1109/SMC53992.2023.10394418)

## Preparation
### Dataset
To run our code, choose between obtaining the dataset from [this link](https://sail.usc.edu/iemocap/) or accessing our preprocessed data [here](https://drive.google.com/file/d/19GcLs3k-xB1R0y1JfX14Z46uPmNKJaLX/view?usp=share). For the processed data, unzip and save it in the data folder after download. If opting for the complete IEMOCAP data, unzip it and process using the file [here](https://github.com/Ruddy202/TRANSFORMER_BASED-Emotion-Recognition)(scripts/data collected.ipynb) or use `!python mocap_data_collect.py`.

The dataset includes around ten emotions, but our study focuses on four: anger, neutral, excitement, and sadness. The processed data file exclusively contains these emotions. If you want more detected emotions, process the data independently.</p>

### How to run file:
After data processing:

1. Run any of these files (Speech, TextBERT, MotionCap)
	* Speech_Wav2vec: for training on speech only. Find fine-tuning details [here](https://www.tensorflow.org/hub/tutorials/wav2vec2_saved_model_finetuning).
    > Speech data was processed separately. 
	* TextBERT: for training on text.
	* MotionCap: for training on motion capture (Mocap_Rotate_Adam or SGD).
	* Concatenation: used to train all three modalities (speech + text + motion capture).

2. Additional files can be run for comparison purposes (Pairwise_Concat and Ablation):
 	* Pairwise_Concatenation: combines two modalities instead of three.
 	* Ablation: includes concatenation files trained using different optimizers.

### Where to run the code: 
The code can be executed on Google Colab, Kaggle, or create your own environment on your machine.
```
The files most pertinent...
.
├── ...
├── codes                    
│       ├── Ablation          
│   ├── Speech_Wav2vec
|   ├── TextBERT
|   ├── Mocap_Rotate_...         
│   └── Concatenation_...                
├── data
└── Readme 
```

## Reference

If you use this repository, please cite the [published paper](https://doi.org/10.1109/SMC53992.2023.10394418):

```bibtex
@inproceedings{patamia2023multimodal,
  title     = {Multimodal Speech Emotion Recognition Using Modality-Specific Self-Supervised Frameworks},
  author    = {Rutherford Agbeshi Patamia and Paulo E. Santos and Kingsley Nketia Acheampong and Favour Ekong and Kwabena Sarpong and She Kun},
  booktitle = {2023 IEEE International Conference on Systems, Man, and Cybernetics (SMC)},
  year      = {2023},
  pages     = {4134--4141},
  publisher = {IEEE},
  doi       = {10.1109/SMC53992.2023.10394418},
  url       = {https://doi.org/10.1109/SMC53992.2023.10394418}
}
```







