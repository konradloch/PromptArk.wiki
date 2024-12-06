# Welcome to the PromptArk wiki!

Build, store, analyze and get feedbacks of your LLM prompts and outputs used in your services. Just a tool for prompt engineering in sofware engineering.

## Main ideas

### Concept
LLM calls are made on client side. PromptArk does't trigger LLM directly, it focus only on prompts.
Clients comunicate via PromptArk API or SDK.

![image](https://github.com/user-attachments/assets/91c8f9e1-e2dc-480d-8e55-52e9f7683642)

### Usage
PromptArk is designed as a tool to facilitate the management of prompts in applications using language models (LLM). It solves the key problem of having to store prompts directly in the application or in external configurations, changing the traditional approach from static to dynamic.

One important component of the system is the ability to upload LLM-generated results to PromptArk. This allows them to be easily stored and reused, eliminating the need to search through logs or other sources. This makes it possible to effectively compare LLM results and corresponding prompts, which is particularly useful in the process of analyzing the quality of generated responses.

In addition, PromptArk offers a module supporting A/B testing, which allows you to evaluate the effectiveness of different prompts in varied scenarios. There is also feedback module that allows both manual evaluation of prompt results and collection of feedback from users, which supports continuous optimization of the process.

## Modules
Below are described the modules and their functionalities.

### Publisher

### Group

### Prompt Creator

### Analyzer

### Feedback