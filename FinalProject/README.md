# MIDI GPT-2 Generation Model
This project implements a GPT-2 based model for generating MIDI music sequences using deep learning. The model is trained on MIDI files from the MAESTRO dataset, converted to a special JSON format. The model uses HuggingFace's transformers library for training with a pretrained model.

Included in the project repository are sample midis from the Maestro dataset, training data consisting of encoded midis and a sample of generated songs that were created with the model. All code is included in FinalProjectAI-Music_Generator_Tara.

## Features

* Pretrained GPT-2 model fine-tuned on MIDI data
* HuggingFace Transformer integration for efficient training
* Memory-optimized training:
  * Gradient checkpointing
  * Mixed precision training (FP16)
* MIDI processing and generation capabilities
* Support for custom tokenization of MIDI events
* Built-in generation capabilities with temperature control

## Data 

The model uses a subset of midi files from the MASTRO dataset converted into JSON format using Mido. Two composers were usesd for training, with over 300 songs.  

## Requirements

* pip install torch
* pip install transformers
* pip install tqdm
* pip install Mido
* pip install MIDIUtil

## Model Architecture

* Base: GPT-2 (124M parameters)
* Transformer-based architecture
* Additional special tokens for MIDI events
* Maximum sequence length: 1024 tokens

## Training Parameters

* Learning rate: 5e-5
* Warmup steps: 500
* Batch size: 32
* Epochs: 18
* Optimizer: adamw_torch_fused
* Training Mode: Causal Language Modeling

## Generation Parameters

* Temperature: 0.7 (default)
* Maximum length: 1024 tokens
* Sampling with top-k and nucleus sampling

## License

[MIT](https://choosealicense.com/licenses/mit/)
