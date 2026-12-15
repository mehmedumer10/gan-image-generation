<p align="center"><img src="docs/images/banner.jpg" alt="Image generation with GANs banner" width="100%"></p>

# Image generation with GANs

Two deep convolutional GANs (DCGANs): one in PyTorch on Tiny ImageNet colour images, one in TensorFlow on Fashion-MNIST clothing images. Each saves a grid of generated samples as it trains, so you can watch the generator improve.

<p align="center"><img src="docs/images/how-it-works.png" alt="How Image generation with GANs works" width="100%"></p>

## Models

| Notebook | Data | Framework | Training |
| --- | --- | --- | --- |
| `dcgan_tiny_imagenet_pytorch.ipynb` | Tiny ImageNet (200 classes, 64 × 64 colour) | PyTorch | 100 epochs, sample grid saved each epoch |
| `dcgan_fashion_mnist_tensorflow.ipynb` | Fashion-MNIST (70,000 images, 28 × 28) | TensorFlow / Keras | 100 epochs, batch 128, loss curves for both networks |

Both follow the DCGAN pattern: a generator of transposed convolutions turns random noise into an image, and a convolutional discriminator scores images as real or generated. The two are trained against each other.

## Samples

`samples/epoch_001.png` and `samples/epoch_100.png` show the Tiny ImageNet generator at the start and end of training: colour and texture emerge, but objects remain unrecognisable, which is typical for a plain DCGAN on 200 mixed classes. The Fashion-MNIST notebook also includes t-SNE and PCA views of the data.

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)

## License

MIT. See [LICENSE](LICENSE).
