# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm

1. Start the program.
2. Select Text Summarization as the application.
3. Enter the input text that needs to be summarized.
4. Create a basic prompt asking AI to summarize the given text.
5. Upgrade the prompt by assigning a specific role to AI (Role Prompt).
6. Add background information to explain the purpose of summarization (Context Prompt).
7. Add specific rules such as word limit and simple language (Constraint Prompt).
8. Specify the required structure of the summary (Output Format Prompt).
9. Combine all the prompt structures to create a final optimized prompt.
10. Submit each prompt to the AI model.
11. Observe and compare the generated outputs.
12. Stop the program.
## Output
Input Text:

Artificial Intelligence is transforming various industries. It helps businesses automate tasks, improve decision-making, reduce human effort and increase productivity. AI is widely used in healthcare, education, banking and transportation.

1. Basic Prompt
A simple instruction given to AI without additional details.
```
Summarize the following text:

Artificial Intelligence is transforming various industries.
It helps businesses automate tasks, improve decision-making,
reduce human effort and increase productivity.
AI is widely used in healthcare, education, banking and transportation.
```

Expected Output:

Artificial Intelligence improves productivity by automating tasks and supporting decision-making. It is used in industries such as healthcare, education, banking and transportation.


2. Role Prompt Output:

Assign a specific role to AI so that it responds from that perspective.

Prompt:
```

Act as a professional content summarizer.
Summarize the following text in simple English:

Artificial Intelligence is transforming various industries.
It helps businesses automate tasks, improve decision-making,
reduce human effort and increase productivity.
AI is widely used in healthcare, education, banking and transportation.
```
Expected Output:

AI is changing many industries by automating work, reducing human effort and improving decisions. It is commonly used in healthcare, education, banking and transportation.


3. Context Prompt
Provide background information to help AI understand the purpose of the task.
```
I am a college student preparing notes for my examination.
Summarize the following text so that I can understand
and remember the important points easily.

Artificial Intelligence is transforming various industries.
It helps businesses automate tasks, improve decision-making,
reduce human effort and increase productivity.
AI is widely used in healthcare, education, banking and transportation.
```
Expected Output:

Artificial Intelligence (AI) is changing different industries.

Important points:
- Automates tasks.
- Reduces human effort.
- Improves decision-making.
- Increases productivity.
- Used in healthcare, education, banking and transportation.


4. Constraint Prompt
Give specific rules or limitations that AI must follow.
```
Summarize the following text using these constraints:
1. Use simple English.
2. Write only 3 sentences.
3. Keep the summary under 50 words.
4. Include all important information.
5. Do not add outside information.

Text:
Artificial Intelligence is transforming various industries.
It helps businesses automate tasks, improve decision-making,
reduce human effort and increase productivity.
AI is widely used in healthcare, education, banking and transportation.
```
Expected Output:

Artificial Intelligence is transforming many industries. It automates tasks, reduces human effort, improves decision-making and increases productivity. It is widely used in healthcare, education, banking and transportation.



5. Output Format Prompt
Tell AI exactly how the final answer should be organized.

Prompt:
```

Summarize the following text in this format:

Title:
Short Summary:
Key Points:
Conclusion:

Use simple English and bullet points.

Text:
Artificial Intelligence is transforming various industries.
It helps businesses automate tasks, improve decision-making,
reduce human effort and increase productivity.
AI is widely used in healthcare, education, banking and transportation.

```
Expected Output:

Title: Applications of Artificial Intelligence

Short Summary:
AI helps industries work faster and more efficiently.

Key Points:
- Automates tasks.
- Reduces human effort.
- Improves decision-making.
- Increases productivity.
- Used in healthcare, education, banking and transportation.
Conclusion:
AI plays an important role in improving modern industries.
6. Final Prompt (Combining All Structures)
This is the upgraded prompt combining all five techniques.
```
Role:
Act as an expert academic content summarizer.

Context:
I am a college student preparing examination notes.
I need a summary that is easy to understand, learn and remember.

Task:
Summarize the given text about Artificial Intelligence.

Constraints:
1. Use simple English.
2. Include all important information.
3. Avoid unnecessary explanations.
4. Do not add information that is not in the original text.
5. Keep the summary within 50 words.

Output Format:
1. Title
2. Short Summary
3. Key Points (bullet points)
4. Conclusion

Text:
Artificial Intelligence is transforming various industries.
It helps businesses automate tasks, improve decision-making,
reduce human effort and increase productivity.
AI is widely used in healthcare, education, banking and transportation.
```


## Result

Thus, different prompt structures were designed and implemented successfully. The final combined prompt generated a clear, accurate and well-organized summary.
