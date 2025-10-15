## Data overview
![demo](Figures/dataset.png)


### Ceres50
- A dataset of 50 high-resolution (HR) grayscale remote-sensing images of the dwarf planet Ceres. Selected to cover diverse surface morphologies, including crater fields, ridge–trough terrains, smooth plains, and high-albedo spots, to reduce content bias. 
- Each image is normalized to a consistent dynamic range and standardized to 1024×1024 pixels.


## Data structure

```
CERES-50/
├── README.md
├── dataset/                    
│   ├── Ceres-50/           # Ceres-50 dataset
│   │    ├── HR
│   │        ├── 0001.png    
│   │        ├── 0002.png   
│   │        ...   
│   │        ├── 0050.png   
├── Figures/                # Dataset preview images
└── prepare_dataset.py      # Degradation script for blind super-resolution
```

## Data Preparation
To generate degraded inputs for blind super-resolution, place your high-resolution images under datasets/Example/HR/ (e.g., `data/datasets/Ceres50/HR/example.png`), and run this command:

```bash
cd data
python prepare_dataset.py  --sf 2 --dataset Example
```
If you want to generate degraded inputs of Ceres-50 for blind super-resolution, you can run this command:
```bash
cd data
python prepare_dataset.py  --sf 2 --dataset Ceres-50
```
If you want to adjust the degradation(eg. remove the additive gaussian noise), you can run this command or adjust `prepare_dataset.py`:
```bash
cd data
python prepare_dataset.py  --sf 2 --dataset Example  --noise_im 0
```
## Acknowledgement
- Please notice that this dataset is made available for academic research purpose only.
- The dataset are collected from [NASA's Small Bodies Node](https://pdssbn.astro.umd.edu/). 
- The codes are based on [DDSR](https://github.com/XYLGroup/DDSR). Please also follow their licenses. Thanks for their great works.


