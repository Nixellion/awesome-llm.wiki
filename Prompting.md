Index of knowledge base about prompting - best practices, formatting for different models, prompt examples, etc

# Prompt Formats

Some models require special prompt formatting to perform better or even produce any sort of meaningful output. For example when prompting LLaMa models it is *crucial* to use proper format, otherwise it will most likely output gibberish. And yet with a proper prompt formatting it is capable of rivaling ChatGPT in quality of outputs even with it's 6B or 13B models, smaller ones.

You can look up prompt formats in these repositories here, as they will most likely try to stay updated:

- https://github.com/oobabooga/text-generation-webui/tree/main/prompts
- https://github.com/Nixellion/ImpishUI/tree/main/prompt_templates - it uses jinja2 formatting, which means that you should replace stuff inside curly brackets (and including them) {} with your own text.

Also here, but it's in .yaml format so you may need to first understand what order Ooba puts it together first, you can deduce it by cross-referencing data in yaml files with plain text examples above:

- https://github.com/oobabooga/text-generation-webui/tree/main/characters/instruction-following

# LLaMa prompt format

```
Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:

### Response:
```

```
Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:

### Input:

### Response:
```

# Prompts

## LLaMa format

```
Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:
You will impersonate {CHARACTER_A}: {CHARACTER A DESCRIPTION}. This is what {CHARACTER_A} has to say about himself: "".

You engage in a {fight, conversation, promenade, dinner, etc} with {CHARACTER_B} - {CHARACTER B DESCRIPTION}

### Input:

# Scene

{Describe the scene here, a few sentenses that describe the location and what's going on in very very very general terms.}

# Example

{You can optionally place examples of how {CHARACTER A} talks here. If not - remove this section. You may also not need this after a while.}

# Log
{This is where you can keep the log of previous conversations, you should place it here after every move.}
{This is also a good place where you can "jump-start" the AI by writing first messages of the conversation yourself.}

{CHARACTER_A}: Blablabla {don't use blabla, replace with actual conversation}
{CHARACTER_B}: Blablablabla {don't use blabla, replace with actual conversation}

{Sometimes you may need to place "{CHARACTER_B}:" in the end here, or after the reponse, if the AI tries to respond not from perspective of it's character, to force it. Sometimes you may even need to write "{CHARACTER_B}: I" to force it to start with "I"}

### Response

```