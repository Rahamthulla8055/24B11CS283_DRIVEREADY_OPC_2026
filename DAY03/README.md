# Day 3 – Your First AI Agent

## 1. Introduction

This project demonstrates the development of an AI-powered chatbot for Sweet Crumbs Home Bakery using LangChain and Groq API. It introduces prompt templates, conversation history, LLM chains, and automated testing using CSV files.

## 2. Objective

- To understand the basics of AI agents.
- To integrate Groq LLM with LangChain.
- To create reusable prompt templates.
- To maintain conversation history.
- To generate responses using an LLM chain.
- To test chatbot responses using CSV files.

## 3. Technologies Used

- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API
- GPT-OSS 120B
- CSV

## 4. Installation and Requirements

Install the required libraries:

```python
!pip install -q langchain langchain-groq
```

## 5. Groq API Key Configuration

The Groq API key is required to connect the application with the language model.

Steps:
1. Create an account on Groq.
2. Generate a Groq API key.
3. Open Google Colab.
4. Navigate to the Secrets section.
5. Add a secret named `GROQ_API_KEY`.
6. Allow notebook access to the secret.

The API key is accessed using the Google Colab userdata module.

## 6. Introduction to LangChain

LangChain is a framework used to develop applications powered by Large Language Models.

In this project, LangChain is used to:
- Connect with the Groq language model.
- Create prompt templates.
- Maintain conversation context.
- Process user questions.
- Generate chatbot responses.

## 7. Initializing the LLM

The `ChatGroq` class is used to initialize the Groq language model.

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0.3
)
```

## 8. Prompt Templates

A prompt template defines how instructions and user questions are provided to the language model.

In this project, `ChatPromptTemplate` is used to create a structured prompt containing:
- System message
- Conversation history
- Human question

## 9. MessagesPlaceholder

`MessagesPlaceholder` is used to insert previous conversation messages into the prompt.

It helps the chatbot understand the previous conversation and provide context-aware responses.

## 10. Creating an LLM Chain

An LLM chain connects the prompt template, language model, and output parser.

```python
chain = prompt | llm | StrOutputParser()
```

Here:
- Prompt prepares the input.
- LLM generates the response.
- StrOutputParser converts the output into a string.

## 11. Conversation History

Conversation history allows the chatbot to remember previous interactions.

In this project, a list named `history` stores human and AI messages.

The `ask()` function:
1. Accepts the user's question.
2. Sends the question and previous history to the chain.
3. Generates an answer.
4. Updates the conversation history.
5. Returns the response.

## 12. Creating the Bakery AI Assistant

The chatbot is designed for Sweet Crumbs Home Bakery.

**Bakery Information:**

- Plum Cake – ₹500
- Chocolate Cake – ₹650
- Cupcake – ₹80 each
- Orders require 24 hours' notice.
- All cakes have eggless versions.

**Rules:**
- Never promise a delivery time or place.
- If information is unavailable, respond with "I'll check with the owner."
- Calculate order totals carefully.
- Keep responses under 50 words.
- Respond in English or Telugu based on the customer's language.

## 13. CSV-Based Testing

CSV (Comma-Separated Values) is a file format used to store tabular data.

In this project, CSV files are used to test chatbot responses.

The `run_tests()` function:
1. Reads questions from `test.csv`.
2. Sends each question to the LLM chain.
3. Checks whether the expected text is present in the response.
4. Displays PASS or FAIL.
5. Calculates the overall test success percentage.

The CSV file contains two columns:

- `question` – Customer question.
- `must_include` – Expected text that must appear in the answer.

## 14. Execution and Output

**Example Input:**

```text
Hi, I'm Ravi. Do you make eggless cakes?
```

The chatbot responds based on the bakery information.

**Next Input:**

```text
What's my name?
```

The chatbot uses conversation history to identify the customer's name as Ravi.

The testing function also displays PASS or FAIL results for the questions in `test.csv`.

## 15. Learning Outcomes

- Understood the basics of AI agents.
- Learned LangChain integration with Groq.
- Created structured prompt templates.
- Used MessagesPlaceholder for conversation history.
- Built an LLM processing chain.
- Learned to maintain conversational context.
- Performed automated chatbot testing using CSV files.

## 16. Conclusion

This project provides practical experience in building an AI-powered conversational assistant using LangChain and Groq. It demonstrates prompt templates, conversation memory, LLM chains, and automated testing to create a more interactive and reliable chatbot.

## 17. Project Structure

```text
Day-03/
│
├── Task03.py
├── test.csv
└── README.md
```
