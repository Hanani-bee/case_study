# Monocular Depth Estimation Using YOLO26n-Depth

A computer vision project exploring how depth information can be extracted from a single RGB image.

This project fine-tunes **YOLO26n-Depth** using the **NYU Depth V2 dataset** and compares its predictions with the original pretrained YOLO26n-Depth and Depth Anything V2-S.

## How It Works

The project takes an ordinary RGB image and generates a corresponding depth map, providing a visual representation of the distance of objects and surfaces from the camera.

The workflow includes:
- Preparing indoor RGB images and depth maps from NYU Depth V2.
- Fine-tuning YOLO26n-Depth on the training dataset.
- Generating depth predictions using three different models.
- Comparing their predictions against ground-truth depth maps.

## Models

| Model | Description |
|---|---|
| YOLO26n-Depth (Pretrained) | Original pretrained model |
| YOLO26n-Depth (Fine-tuned) | Model fine-tuned on NYU Depth V2 |
| Depth Anything V2-S | Reference model for comparison |

## Results

Fine-tuning improved YOLO26n-Depth's depth prediction performance. Depth Anything V2-S achieved the highest accuracy, while YOLO26n-Depth offered a more efficient alternative.

## Live Demonstration

![Live Demonstration](live-demo.png)

## Technologies

Python · PyTorch · Ultralytics · Hugging Face Transformers · Google Colab

## Links
- **Repo:** [NYU Depth App](https://github.com/Reserted/nyu-depth-app)
- **Huggingface:** [NYU Depth App](https://huggingface.co/spaces/reserted1/Depth_Estimation)
  
## Collaborators

- **[Sevare](https://reserted.github.io/Data-Science-Portfolio/)**
- **[Llesis](https://hanani-bee.github.io/Hannah-s-Portfolio/)**
- **[Ragot](https://jadenatasha.github.io/Portfolio/intro.html)**
- **[Bajao](GITHUB_PROFILE_URL)**
- **[Mallari](https://mallariroquekyle-prog.github.io/ds-portfolio/intro.html)**
