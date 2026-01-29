# Natural Language Processing

Papers and resources on text understanding, generation, and conversational AI in production.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2016 | Yahoo | Abusive Language Detection | Content moderation |
| 2016 | Google | [Smart Reply](./2016-Google-SmartReply-EmailAutomation.md) | Automated email responses |
| 2017 | LinkedIn | Building Smart Replies | Professional messaging |
| 2019 | LinkedIn | NLP Helps Members Get Support | Customer service NLP |
| 2019 | Google | Gmail Smart Compose | Real-time writing assistance |
| 2019 | Amazon | Goal-Oriented End-to-End Conversational Models | Task-oriented chatbots |
| 2019 | Stitch Fix | Give Me Jeans not Shoes (BERT) | Fashion understanding |
| 2020 | LinkedIn | DeText: Deep NLP Framework | Open-source NLP toolkit |
| 2020 | Google | SmartReply for YouTube | Video comment responses |
| 2020 | Google | Neural Answers in Tables | Structured data QA |
| 2020 | Google | Reducing Gender Bias in Translate | Fairness in NLP |
| 2020 | Facebook | AI for Hate Speech Detection | Content moderation at scale |
| 2020 | Facebook | State-of-the-Art Chatbot | Open-domain dialogue |
| 2020 | Facebook | Real-Time Text-to-Speech | Speech synthesis |
| 2020 | Facebook | TransCoder: Code Translation | Programming language translation |
| 2020 | Gojek | NLP for Pickup Location Naming | Geocoding with NLP |
| 2020 | Baidu | Open-Domain Chatbot (Chinese/English) | Multilingual dialogue |
| 2020 | Google | PEGASUS: Text Summarization | Abstractive summaries |
| 2020 | Salesforce | Photon: Text-to-SQL | Natural language databases |
| 2020 | Salesforce | GeDi: Controlling Language Models | Safe text generation |
| 2020 | Airbnb | WIDeText: Multimodal Deep Learning | Text + image understanding |
| 2021 | Facebook | Textless NLP: Speech Generation | Audio-to-audio models |
| 2021 | Microsoft | Reducing Text Similarity Runtime | Efficient similarity |
| 2021 | Google | Grammar Correction on Pixel | On-device NLP |
| 2022 | Google | Auto-generated Summaries in Docs | Document summarization |
| 2022 | Google | ML-Enhanced Code Completion | Developer productivity |
| 2022 | PayPal | Conversational Sentiment Analysis | Customer feedback analysis |

## Key Themes

### 1. Text Understanding Tasks
- **Classification** - Spam detection, sentiment analysis, intent recognition
- **Named Entity Recognition (NER)** - Extracting names, dates, locations from text
- **Question Answering** - Finding answers in documents or knowledge bases
- **Summarization** - Condensing long documents into key points

### 2. Text Generation Tasks
- **Response suggestion** - Smart Reply, autocomplete
- **Translation** - Language-to-language conversion
- **Summarization** - Creating abstracts from long content
- **Creative writing** - Story generation, marketing copy

### 3. Challenges in Production NLP
- **Latency requirements** - Users expect instant responses (< 100ms)
- **Safety and toxicity** - Generated text must never be harmful
- **Multilingual support** - Global products need many languages
- **Personalization** - Adapting tone and style to users

### 4. Modern Approaches

| Era | Approach | Characteristics |
|-----|----------|-----------------|
| Pre-2018 | Feature engineering + ML | Hand-crafted features, task-specific models |
| 2018-2020 | Fine-tuned BERT/transformers | Pre-trained models, transfer learning |
| 2020+ | Large Language Models (LLMs) | Few-shot learning, prompt engineering |

## NLP Pipeline

```
Raw Text → Preprocessing → Encoding → Model → Post-processing → Output
   ↓           ↓              ↓         ↓            ↓
  Input    Tokenization   Embeddings  Transformer  Filtering
  text     Lowercasing    BERT/GPT    Inference    Safety checks
           Cleaning                               Formatting
```

## Safety in Production NLP

| Risk | Mitigation |
|------|------------|
| Offensive output | Blocklist filtering, classifier gating |
| Private info leakage | Differential privacy, data sanitization |
| Hallucination | Grounding in retrieved documents |
| Bias | Debiasing training data, fairness metrics |
