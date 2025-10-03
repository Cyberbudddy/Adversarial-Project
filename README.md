Table of contents

Structure

Requirements

Quickstart / Demo

Train from scratch

Evaluate robustness across epsilons

Notes on model files & Git LFS

Security note

Reproducibility tips

License & contact

Structure

A suggested repo layout:

Adversarial-Project/
├─ models/
│  └─ adv_trained_model.pth      # (optional) trained weights
├─ notebooks/
│  └─ adv_demo.ipynb
├─ src/
│  ├─ model.py                   # model architecture (Net or ResNet)
│  ├─ train.py                   # training loop (standard + adversarial)
│  ├─ attack.py                  # PGD and helpers
│  └─ eval.py                    # evaluation scripts (clean & robust)
├─ run_demo.py                   # minimal demo for clean vs adversarial image
├─ requirements.txt
├─ README.md
└─ .gitignore

Requirements

Save this as requirements.txt (example — GPU vs CPU variations noted below):

torch==2.5.1+cu121
torchvision==0.18.1+cu121
numpy==1.25.0
matplotlib==3.8.0
tqdm==4.66.1
Pillow==10.0.0


If you want CPU-only (no CUDA), install the CPU builds instead:

pip install torch==2.5.1+cpu torchvision==0.18.1+cpu numpy matplotlib tqdm Pillow


Install everything:

pip install -r requirements.txt
Quickstart / Demo
This demo loads a saved model, picks one CIFAR-10 test image, shows the model prediction on the clean image and on a PGD adversarial image, and plots them side-by-side.
Run (example):
python run_demo.py --model models/adv_trained_model.pth --device cpu
What run_demo.py does
Recreates the model architecture from src/model.py
Loads state_dict from the given model path
Samples a random test image
Generates a PGD adversarial example (ε=8/255, steps=10 by default)
Prints labels & predictions and plots the two images
If models/adv_trained_model.pth is not present, either
Train locally with src/train.py.

Train from scratch

Example (train adversarially using PGD during training):

python src/train.py \
  --dataset cifar10 \
  --epochs 100 \
  --batch-size 128 \
  --lr 0.001 \
  --adv-eps 8/255 \
  --adv-steps 10 \
  --save-path models/adv_trained_model.pth \
  --device cuda


src/train.py should:

Load dataset (CIFAR-10)

Define model (src/model.py)

For each batch, generate adversarial examples with PGD and train on those

Periodically evaluate clean and robust accuracy and save checkpoints

For fast experimentation use --epochs 10 and smaller batch size.

Evaluate robustness across epsilons

Use src/eval.py or the snippet below to produce a table/plot of robust accuracy vs ε:

python src/eval.py --model models/adv_trained_model.pth --eps_list 2/255 4/255 8/255 12/255 --device cpu


Typical example output:

Clean accuracy: 83.24%
Eps=2/255 -> Robust Acc (PGD-20): 65.1%
Eps=4/255 -> Robust Acc (PGD-20): 52.3%
Eps=8/255 -> Robust Acc (PGD-20): 39.1%
Eps=12/255 -> Robust Acc (PGD-20): 22.7%


Use max_batches flag for quick demos (limits number of test batches to speed up demo).

Notes on model files & Git LFS

If the .pth files are > 50–100 MB, use Git LFS to track them:

git lfs install
git lfs track "*.pth"
git add .gitattributes
git add models/adv_trained_model.pth
git commit -m "Add model via LFS"
git push
Prefer saving model weights only (state_dict) — torch.save(model.state_dict(), path) — and load with:
model = Net()
model.load_state_dict(torch.load(path, map_location=device))
This avoids insecure/untrusted pickle execution.
Security note
Do not execute torch.load() on pickled objects from untrusted sources — it can run arbitrary code. Always load state_dict into your known model architecture. Add a clear warning in your README and code.
Reproducibility tips
Set random seeds in your code:
import random, numpy as np, torch
random.seed(0)
np.random.seed(0)
torch.manual_seed(0)
if torch.cuda.is_available(): torch.cuda.manual_seed_all(0)

Optionally provide a short Colab notebook that runs the demo (easy for recruiters to try).
License & contact
Add a license (MIT recommended) in LICENSE so others know how they can use your code.
