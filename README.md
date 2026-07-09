# SwasthyaLink

## 💻 Setup & Execution Instructions

### Prerequisites
* **Hardware Acceleration:** Ensure your notebook instance has an active **GPU T4 x2** accelerator enabled to handle model weights effortlessly.
* **Internet Configuration:** Toggle internet access **ON** in your notebook settings sidebar to pull remote package links and download hub configurations.

### Step-by-Step Deployment

1. **Install Ecosystem Dependencies:**
   Execute this command to install the required interface, audio pipeline, and deep learning framework packages:
   ```bash
   pip install -q --upgrade keras-nlp keras gradio transformers torch accelerate gtts
   
1.Initialize Environment & Data Layers:
Run your initialization cells sequentially to:

->Set the backend execution map ```(os.environ["KERAS_BACKEND"] = "torch").```

->Structure and cache local scheme policy dictionaries ```(knowledge_base).```

->Clean active device memory and flush existing global VRAM allocations.

->Lock onto your targeted GPU device ```(cuda:0)``` and stream the Gemma 1.1 Instruct 2B (V3) preset weights alongside the open-source OpenAI Whisper-Tiny transformer model pipeline.

2.Launch the Active Application Portal:
Execute your final cell containing the ```ui.Blocks``` UI configuration map to initiate your local tunnel and generate a shareable proxy link:
  ```Python
  app.launch(share=True)
```
Click the generated ```.gradio.live``` URL in your cell output to launch the operational interactive portal dashboard.
