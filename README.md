# GMVAE-py
GMVAE for protein data

### Environment
- python 3.8+
torch>=1.8.0
pandas>=1.3.0
numpy>=1.19.0
scikit-learn>=0.24.0
matplotlib>=3.3.0
seaborn>=0.11.0
scipy>=1.7.0

### parameter setting
# in main.py
args.input_size = 5347          # number of proteins
args.num_classes = 10           # expected number of clusterings
args.gaussian_size = 64         # gaussian size
args.epochs = 100               # training epochs
args.init_temp = 2.0            # Gumbel initial temp
args.min_temp = 1.0             # Gumbel minimum temp
args.rec_type = 'mse'           # use mse loss

### Reference
https://github.com/YurunT/GMM-VAE/tree/a72c9ac65f3f61d71e714536a75946f51bcf9f4c/GMVAE
