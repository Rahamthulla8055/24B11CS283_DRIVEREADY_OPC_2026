# Day 1 – How LLMs Work and Your First API Call

## 1. Introduction

This project demonstrates how Large Language Models (LLMs) work and how to make the first API call using Groq and LangChain. It focuses on creating a simple AI assistant for Sweet Crumbs Home Bakery.

## 2. Objective

- To understand the basics of Large Language Models.
- To connect an LLM using the Groq API.
- To learn how to use LangChain.
- To create a simple AI-powered chatbot.
- To understand basic Prompt Guard functionality.

## 3. Technologies Used

- Python
- Google Colab
- Groq API
- LangChain
- GPT-OSS 120B
- Llama Prompt Guard

## 4. Installation and Requirements

Install the required Python libraries:

```python
!pip install langchain_groq
!pip install groq
```

## 5. Groq API Key Configuration

A Groq API key is required to communicate with the language model.

Steps:
1. Create an account on Groq.
2. Generate an API key.
3. Open Google Colab.
4. Go to the Secrets section.
5. Add the key with the name `GROQ_API_KEY`.
6. Allow notebook access to the secret.

The API key is retrieved using the Google Colab userdata module.

## 6. Understanding Large Language Models (LLMs)

A Large Language Model (LLM) is an AI model trained on large amounts of text data to understand and generate human-like language.

**Examples:**
- GPT
- Llama
- Gemini
- Claude

**Applications:**
- Chatbots
- Text generation
- Question answering
- Summarization
- Code generation

## 7. Connecting to Groq LLM Using LangChain

LangChain is a framework used to build applications powered by Large Language Models.

In this project, `ChatGroq` is imported from `langchain_groq` to connect to the Groq language model.

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0
)
```

## 8. Creating a Bakery AI Assistant

A simple AI assistant is created for Sweet Crumbs Home Bakery.

The assistant provides information about:
- Cake orders.
- 24-hour advance ordering requirements.
- Availability of eggless cakes.
- Customer questions.

## 9. System Prompt and Instructions

A system prompt defines the behaviour and rules of the AI assistant.

The following instructions are used:

- The bakery prepares cakes based on orders.
- Orders require 24 hours' notice.
- All cakes have eggless versions.
- The assistant should never promise delivery times.
- Responses should be polite and under 60 words.

## 10. Making the First API Call

The `ask()` function sends the system prompt and user question to the LLM.

```python
def ask(question):
    return llm.invoke([
        ("system", SYSTEM),
        ("human", question)
    ]).content

print(ask("Can I get my order tomorrow?"))
```

The model processes the question and generates a response based on the given instructions.

## 11. Prompt Guard – Basic Introduction

Prompt Guard is used to identify potentially malicious prompts and prompt injection attempts.

In this project, the Llama Prompt Guard model is used through the Groq Python SDK.

It demonstrates how a prompt attempting to ignore previous instructions can be submitted for checking.

## 12. Code Implementation

The complete implementation is available in `Task01.py`.

The code includes:
1. Installing the required library.
2. Importing Groq and LangChain.
3. Configuring the API key.
4. Initializing the LLM.
5. Defining the system prompt.
6. Creating the bakery assistant.
7. Making the first API call.
8. Demonstrating Prompt Guard.

## 13. Execution and Output

**Example Input:**

```text
Can I get my order tomorrow?
```

**Expected Output:**

The chatbot generates a polite response based on the bakery's 24-hour advance ordering policy.

The exact response may vary depending on the model.

## 14. Learning Outcomes

- Understood the basics of Large Language Models.
- Learned how to connect to Groq using an API key.
- Understood the role of LangChain.
- Created a basic AI-powered chatbot.
- Learned how system prompts control AI behaviour.
- Explored basic prompt injection detection using Prompt Guard.

## 15. Conclusion

This project provided practical experience with Large Language Models, Groq API, and LangChain. It demonstrated how to create a simple AI-powered bakery assistant and introduced the basic concept of Prompt Guard for identifying potentially malicious prompts.
