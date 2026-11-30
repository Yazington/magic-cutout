# magic-cutout

An image segmentation model built and trained from scratch in PyTorch. It follows the design in Apple's research post [On-device Panoptic Segmentation for Camera Using Transformers](https://machinelearning.apple.com/research/panoptic-segmentation), with a MobileNetV4-style encoder. Given a 512 × 384 photo of a person, it labels every pixel with one of 13 classes. In the sample output below, these include the background and parts of the person, such as the hair, face, top, trousers and shoes.

All the code is in [`main.ipynb`](main.ipynb).

## How it works

The model (`Segmenter` in the notebook) has four parts:

1. **Encoder.** A MobileNetV4-style network built from Universal Inverted Bottleneck blocks (`FusedIB`, `ExtraDW`, `ConvNext`, `IB`). The layers come from a CSV table, one row per block. It turns the 512 × 384 input into a 16 × 12 map with 256 channels and keeps skip connections on the way down.
2. **Transformer.** The 192 encoder tokens get learned 2D position embeddings and go through a 10-layer transformer encoder. A 5-layer transformer decoder with 16 learned queries then outputs 13 × 16 weights, one set of 16 per class.
3. **Decoder.** A mirror of the encoder, built from the same table. Stride-2 layers become upsampling blocks, and encoder features join through U-Net-style skip connections. It outputs 16 feature channels at the full 512 × 384 resolution.
4. **Dynamic convolution.** The transformer's weights are applied to the decoder output as a 1 × 1 convolution. This gives one 512 × 384 mask per class.

Steps 2 to 4 match the HyperDETR design in Apple's post. The transformer only sees the small 16 × 12 map, and its output reaches full resolution through a single 1 × 1 convolution.

The full model has 25.3 million trainable parameters. The code also has a Mobile MQA attention block from MobileNetV4, but the encoder table used here does not include it.

**Loss.** A Dice loss over the classes present in each image, plus a boundary loss: the mean squared error between the Sobel edges of the predicted and true masks.

## Data and training

Data comes from a `Fashion` dataset class in `dataset.py`, using these folders:

- training: `augmented/`
- test: `test_images_preprocessed/` (images) and `segmentation_processed/` (masks)

Masks are RGB images in which each of 13 colors is one class (`CLASS_TO_INDEX` in the notebook). Test images are resized to 512 × 384.

| Setting | Value |
| --- | --- |
| Input size | 512 × 384 (height × width) |
| Batch size | 32 |
| Optimizer | Adam, learning rate 1e-4 |
| Schedule | Cosine annealing |
| Precision | Mixed (`autocast` and `GradScaler`) |
| Seed | 42 |
| Logging | Weights & Biases |

After each epoch, the notebook logs the train and test loss and saves a checkpoint to `checkpoints/` named `<test loss>_<train loss>_epoch_<n>.pth`.

## Results

The run saved in the notebook covers epochs 116 to 139, resumed from a checkpoint. One epoch is 1,615 batches of 32 images. The lowest test loss in that log is 0.1443 at epoch 134, with a training loss of 0.1570. The notebook records loss values only, not IoU or accuracy.

The image below comes from that checkpoint on a test image. After the first row, each row is one class: input, ground truth, then prediction (pixels with softmax probability of 0.95 or more).

<img src="cutout.jpg" alt="Input image, ground truth mask and predicted mask for each of the 13 classes" width="300">

## How to run

The notebook was run with Python 3.11.7. It needs a CUDA GPU, since the boundary loss calls `.cuda()`.

1. Install the packages the notebook imports:

   ```bash
   pip install torch torchvision pandas numpy matplotlib pillow tqdm wandb plotly torchsummary torchview
   ```

   `requirements.txt` belongs to the separate script listed below, not to the model.
2. Add the files the notebook imports but this repo does not include: `dataset.py` (the `Fashion` class), `utils/seed.py` (`seed_everything` and `worker_init_fn`), `architectures/Encoder.csv` and the data folders. The notebook output prints the full encoder table, so the CSV can be rebuilt from it.
3. Create a `checkpoints/` folder. Set `USE_WANDB = False` to train without Weights & Biases.
4. Run the cells in order. The cell that sets `criterion` runs the training loop. If `checkpoints/` is not empty, it resumes from a checkpoint whose name is hard-coded in that cell.
5. For inference, the cells after training load a checkpoint, predict a test batch and plot the masks for each class.

Trained checkpoints are not in the repo.

## Repo layout

- `main.ipynb`: the model, data loading, training loop and evaluation, with saved outputs.
- `cutout.jpg`: the sample output shown above.
- `main.py`, `body.py`, `requirements.txt`, `.github/workflows/submit-to-b12.yml`: a small separate script that sends a signed HTTP request from GitHub Actions. It is not part of the model.
