# Computer Vision

Papers and resources on image understanding, object detection, and visual AI in production.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2017 | Dropbox | [Creating a Modern OCR Pipeline](./2017-Dropbox-OCR-DocumentProcessing.md) | Mobile document scanning |
| 2018 | Airbnb | Categorizing Listing Photos | Property image classification |
| 2019 | Airbnb | Amenity Detection and Beyond | Object detection for amenities |
| 2019 | Microsoft | Recognize Conversations Using Audio and Video | Multimodal meeting transcription |
| 2020 | Facebook | Advancing Product Understanding | Visual shopping |
| 2020 | Google | Neural Weather Model for Precipitation | Weather from satellite images |
| 2020 | Google | ML-based Damage Assessment for Disaster Relief | Crisis response imaging |
| 2020 | Google | RepNet: Counting Repetitions in Videos | Video understanding |
| 2020 | Amazon | Converting Text to Images for Product Discovery | Visual search |
| 2020 | Disney | PyTorch for Animated Character Recognition | Animation analysis |
| 2020 | IBM | Image Captioning as Assistive Technology | Accessibility |
| 2020 | Blue River | AI for AG: ML for Agriculture | Crop analysis |
| 2020 | Tesla | AI for Full-Self Driving | Autonomous vehicles |
| 2020 | Google | On-device Supermarket Product Recognition | Mobile visual search |
| 2020 | Google | Detect Deficient Coverage in Colonoscopy | Medical imaging |
| 2020 | Pinterest | Shop The Look: Visual Shopping System | Fashion recognition |
| 2020 | Google | Automatic Sign Language Detection | Accessibility |
| 2020 | Alibaba | Vision-based Price Suggestion | Visual pricing |
| 2021 | Facebook | COVID-19 Prediction from X-rays | Medical imaging |
| 2021 | Alibaba | Large Scale Face Recognition | Identity verification |
| 2021 | Scribd | Identifying Document Types | Document classification |
| 2021 | Walmart | Visual Representation for Fashion Compatibility | Fashion matching |
| 2021 | Apple | Recognizing People in Photos On-Device | Privacy-preserving recognition |
| 2022 | Google | DeepFusion: Lidar-Camera 3D Detection | Autonomous driving |
| 2022 | Coveo | Contrastive Vision and Language Learning | Fashion understanding |
| 2023 | BazaarVoice | Leveraging CV for Search Ranking | Visual search ranking |

## Key Themes

### 1. Common CV Tasks

| Task | Description | Example Application |
|------|-------------|---------------------|
| Classification | What category is this image? | Is this photo a bedroom or bathroom? |
| Object Detection | Where are objects in the image? | Find all products on a shelf |
| Segmentation | Which pixels belong to what? | Separate foreground from background |
| OCR | What text is in the image? | Read receipt for expense tracking |
| Face Recognition | Who is this person? | Photo organization |
| Visual Search | Find similar images | "Find products that look like this" |

### 2. Production Challenges

- **Inference latency** - Users expect instant results; models must be fast
- **Edge deployment** - Running models on phones/devices with limited compute
- **Diverse inputs** - Real photos are blurry, dark, cropped, and weird
- **Privacy** - Face recognition and personal photos require careful handling
- **Labeling cost** - Getting ground truth for images is expensive

### 3. Model Architecture Evolution

| Era | Typical Architecture | Key Innovation |
|-----|---------------------|----------------|
| 2012-2015 | AlexNet, VGG | Deep CNNs beat handcrafted features |
| 2015-2017 | ResNet, Inception | Skip connections, efficient architectures |
| 2017-2020 | EfficientNet, MobileNet | Mobile-optimized models |
| 2020+ | Vision Transformers (ViT) | Attention mechanisms for images |
| 2022+ | CLIP, Multimodal models | Joint vision-language understanding |

### 4. Deployment Considerations

```
Cloud vs. Edge Trade-offs:

CLOUD INFERENCE:
+ More compute power
+ Easier to update models
- Requires internet
- Latency from network
- Privacy concerns (data leaves device)

EDGE INFERENCE (on-device):
+ Lower latency
+ Works offline
+ Better privacy
- Limited compute
- Harder to update
- Model size constraints
```

## Evaluation Metrics

| Metric | Best For | Notes |
|--------|----------|-------|
| Accuracy | Classification | Simple but can hide class imbalance |
| mAP (mean Average Precision) | Detection | Standard for object detection |
| IoU (Intersection over Union) | Segmentation | Measures overlap with ground truth |
| FPS (Frames Per Second) | Real-time apps | Latency matters for video |
| Character Error Rate | OCR | For text recognition accuracy |

## Privacy in Visual AI

- **On-device processing** - Apple's approach to face recognition keeps data local
- **Federated learning** - Train on user photos without seeing them centrally
- **Differential privacy** - Prevent model from memorizing individual faces
- **Consent and transparency** - Clear about what's being analyzed and why
