# Running Large Language Models at home

Here are some projects that focus on running LLMs locally:

- [Oobabooga text-generation-webui](https://github.com/oobabooga/text-generation-webui)
- [KoboldAI](https://github.com/KoboldAI/KoboldAI-Client)
  - [KoboldAI 4bit fork](https://github.com/0cc4m/KoboldAI)
  - [KoboldCPP](https://github.com/LostRuins/koboldcpp)
- [llama.cpp](https://github.com/ggerganov/llama.cpp)


# Oobabooga text-generation-webui

*text-generation-webui* a gradio web UI for running Large Language Models like LLaMA, llama.cpp, GPT-J, Pythia, OPT, and GALACTICA. Its goal is to become the [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) of text generation.

And so far it does a great job of it with Gradio based UI, support for all sorts of models and ways of running them, good code structure and support for Extensions. 

# KoboldAI

*KoboldAI* is a browser-based front-end for AI-assisted writing with multiple local & remote AI models. It offers the standard array of tools, including Memory, Author's Note, World Info, Save & Load, adjustable AI settings, formatting options, and the ability to import existing AI Dungeon adventures. You can also turn on Adventure mode and play the game like AI Dungeon Unleashed.

Currently it's prompting is not yet optimized for [Instruct models](https://github.com/Nixellion/awesome-llm/wiki/Model-Types#instruct-models) like LLaMa, Alpaca, Vicuna, etc. It is able to run them, but you will need to use a workaround of using Memory field extensively to force instruct-format prompting on it.

# Other LLM resources

![](https://imgs.xkcd.com/comics/standards_2x.png)
- https://github.com/Hannibal046/Awesome-LLM


