This project focuses on detecting grape bunches in vineyard environments using deep learning. The dataset consists of custom-collected images of Black Grapes and Green Grapes. The model explores the impact of different hyperparameters (optimizers and batch sizes) on detection accuracy.

**Dataset Structure**

To ensure the training pipeline runs correctly, the data is organized into the following directory structure:

/dataset

  ├── train/       # Images and labels for model training
  
  ├── val/         # Images and labels for hyperparameter tuning
  
  └── test/        # Images and labels for final performance evaluation

**Train Dataset:**

The largest portion of the data used by the model to learn features (shapes, textures, and colors) of the grapes.

**Validation (Val) Dataset:**

Used during the training process to "fine-tune" the model. It helps in monitoring for overfitting and selecting the best version of the model.

**Test Dataset:**

A completely unseen set of images used only after training is finished to provide an unbiased evaluation of how the model will perform in the real world.

**Training Experiments**

Experiment      Optimizer        Batch Size       Accuracy

Trail-1          SGD              8               84.6%

Trail-2          SGD              16              87.2%

Trail-3          Adam             8               90.2%

**Results & Observations**

Black Grapes: High precision due to the high contrast against green leaves.

Green Grapes: Suffered from camouflage effects. Future iterations may require specialized color augmentation or infrared imagery to better distinguish texture.

  
