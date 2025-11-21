# CNN2EBSegmentation
Convolutional Neural Network made to find small circles in DAPI stained images.
Understanding the Input and Output


✓ Output directory created: segmentation_output\run_20251117_141114


STEP 1: PREPARING DATA


=== Loading TIFF stacks ===
Images shape: (296, 50, 50)
Masks shape: (296, 50, 50)

Processing 296 slice pairs...

✓ Processed 296 image-mask pairs
  - Slices with masks: 295
  - Slices without masks: 1
  - Avg mask pixels: 84.9


STEP 2: SPLITTING DATA

Train set: 236 samples
Val set: 60 samples




STEP 3: CREATING DATASETS

✓ Saved dataset visualization: segmentation_output\run_20251117_141114\2_visualizations\dataset_samples.png


STEP 4: INITIALIZING MODEL

Using device: cpu
Total parameters: 7,701,825



STEP 5: Training Model


STEP 6: GENERATING PREDICTIONS

✓ Saved prediction visualization: segmentation_output\run_20251117_141114\4_predictions\predictions_visualization.png


TRAINING COMPLETE!


📊 Dataset:
   Total samples: 296
   Train samples: 236
   Val samples: 60

🎯 Performance:
   Best validation IoU: 0.8255
   Best validation Dice: 0.8980
   Final validation IoU: 0.8249

💾 All outputs saved to:
   segmentation_output\run_20251117_141114

📁 Directory structure:

   ├── 1_processed_data/     - Processed images and masks
   ├── 2_visualizations/     - Dataset visualizations
   ├── 3_training/           - Training curves and history
   ├── 4_predictions/        - Model predictions
   └── 5_model/              - Saved models

   ├── 1_processed_data/     - Processed images and masks

<img width="1661" height="761" alt="image" src="https://github.com/user-attachments/assets/365f45c1-89d9-4ec8-a18d-e2ed84fcfdfb" />


   <img width="1661" height="762" alt="image" src="https://github.com/user-attachments/assets/29a2199e-0152-46cc-9683-cbf9418d45fb" />

<img width="1484" height="154" alt="image" src="https://github.com/user-attachments/assets/60d4dda8-a6a8-4871-8d18-d331a3dc61fb" />


   ├── 2_visualizations/     - Dataset visualizations

<img width="641" height="1770" alt="image" src="https://github.com/user-attachments/assets/2416f005-36e8-48dc-aa18-48411998dd66" />

   
   ├── 3_training/           - Training curves and history

   <img width="2684" height="731" alt="training_curves" src="https://github.com/user-attachments/assets/bd0af062-880c-4807-81ef-581bd6174a5c" />

<img width="614" height="1114" alt="image" src="https://github.com/user-attachments/assets/0c1db0c6-e39e-4799-9d5b-b009e89968eb" />

<img width="132" height="148" alt="image" src="https://github.com/user-attachments/assets/160fa8dd-153e-4bec-ad63-bcf802505cb4" />

    
   ├── 4_predictions/        - Model predictions
   

   <img width="569" height="1770" alt="Screenshot 2025-11-17 180659" src="https://github.com/user-attachments/assets/75a2dcd5-9e24-42cf-be3d-f14d0ff14979" />

   
   └── 5_model/              - Saved models

   
   <img width="557" height="850" alt="image" src="https://github.com/user-attachments/assets/61fb0e4e-a432-48f1-9395-e3ca2ff3652f" />


   <img width="186" height="128" alt="image" src="https://github.com/user-attachments/assets/2a1c4db1-4b96-454e-bc3b-e46b1f2dfcf2" />




 Segmentation pipeline complete!
============================================================
