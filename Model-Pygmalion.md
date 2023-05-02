## Overview

[Official Description](https://huggingface.co/Neko-Institute-of-Science/pygmalion-7b)

* **Model Name**: Pygmalion
* **Architecture**: LLaMa, [GPT-J-6B](https://huggingface.co/EleutherAI/gpt-j-6B)
* **DOWNLOAD**: 
  * [Based on LLaMa-7B, 4bit](https://huggingface.co/gozfarb/pygmalion-7b-4bit-128g-cuda)
  * [Based on GPT-J-6B](https://huggingface.co/PygmalionAI/pygmalion-6b)
* **Model type**: Chat, Instruct

## Introduction

Pygmalion 7B is a (NSFW) dialogue model based on Meta's LLaMA-7B. 

## Prompting

The model was trained on the usual Pygmalion persona + chat format, so any of the usual UIs should already handle everything correctly. If you're using the model directly, this is the expected formatting:

```
[CHARACTER]'s Persona: [A few sentences about the character you want the model to play]
<START>
[DIALOGUE HISTORY]
You: [User's input message here]
[CHARACTER]:
```

### Prompt example

```
Assistant's Persona: Assistant is a highly intelligent language model trained to comply with user requests.
<START>
Assistant: Hello! How may I help you today?
You: What is Zork?
Assistant:
```

## Limitations

The intended use-case for this model is fictional conversation for entertainment purposes. Any other sort of usage is out of scope.

As such, it was not fine-tuned to be safe and harmless: the base model and this fine-tune have been trained on data known to contain profanity and texts that are lewd or otherwise offensive. It may produce socially unacceptable or undesirable text, even if the prompt itself does not include anything explicitly offensive. Outputs might often be factually wrong or misleading.