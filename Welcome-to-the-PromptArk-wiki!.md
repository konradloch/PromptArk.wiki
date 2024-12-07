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
![image](https://github.com/user-attachments/assets/40270910-7de5-421c-9c20-3935b23b2770)

Publisher is a module in which we can manage prompts that have been made public with a given version.

Here we can create A/B tests for two structurally identical prompts. The prompts must be made public with different versions and the name and number of prompts in the two versions must be identical.

Another functionality is DevMode. It allows us to actively work on prompts. By enabling DevMode, the publicized prompt does not return prompts that were active when published, but returns prompts that are ACTUALLY active.

The last feature is Disabled mode. It causes the return object (in the API) to return a “disabled” variable equal to true. This can be helpful when you want to disable or bypass the execution of a prompt in your development logic. 

### Statistics
Basic statistics related with API usage.

Currently statistics are part of Publisher module.

### Group
![image](https://github.com/user-attachments/assets/144cf867-27fc-489d-9bf6-03e2e00dd2d3)

A group represents a group of prompts that are performed together to produce some final result.

After creating the group and entering it, we move to the Prompt Flow Creator.

### Prompt Flow Creator
![image](https://github.com/user-attachments/assets/2a590697-875b-4250-bab2-ece72985bcad)

Prompt flow creator is a module in which we can design the flow of prompts that are to be executed to achieve some specific result.  For example: the first prompt result generates some categories, the next prompt result for each category returns some general data, at the very end there is a prompt that serves to collect all outputs and returns some given result.

### Prompt Creator
![image](https://github.com/user-attachments/assets/6d7affd2-9946-4dc4-9a92-981d4e99d82a)

Prompt creator is used to build prompts. Creator is divided into different modules. These are the modules that are recommended in the best practices for building prompts. Next to each module is a tool tip that describes the best practices. 

### Analyzer

![image](https://github.com/user-attachments/assets/fb6eb5d8-dd6a-4476-bb43-b03b49334656)

Analyzer is a module into which we can save the results of the results of the executed prompts. Rows in the table are grouped by correlation id.

In the entries you can also send the execution status of individual prompts. On this basis, poor quality or unable to parse prompts can be found. In the future this will be combined with the notification module. 

In prompt results, you can find thumbs up and thumbs down. Each click in thumb results in an entry in the Feedback module. The clicks are unlimited.

### Feedback
![image](https://github.com/user-attachments/assets/f1eec705-ada8-4cd7-8d1c-5bfe900ab4a7)

Entries in feedback are grouped by group name and by publication version. Each entry contains two separate pieces of information. The first is the feedback related to the final output of the group.  The second information is the sum of collected feedback from each prompt. Information for each prompt is visible after expanding the row. 
