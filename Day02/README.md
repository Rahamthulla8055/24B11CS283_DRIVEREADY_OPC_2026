# Day 2 – Prompts that Work, JSON and Python Basics

## 1. Introduction

This project demonstrates how to build an AI-powered chatbot for Sweet Crumbs Home Bakery using the Groq API and Python. It covers prompt engineering, JSON handling, Python decorators, function creation, conversation history, and error handling.

## 2. Objective

- To understand effective prompt engineering.
- To learn how to work with JSON data.
- To use Python functions and decorators.
- To maintain conversation history.
- To connect an LLM using the Groq API.
- To handle API errors and exceptions.

## 3. Technologies Used

- Python
- Google Colab
- Groq API
- GPT-OSS 120B
- JSON
- OpenAI Python SDK

## 4. Installation and Requirements

Install the required libraries:

```python
!pip install -q groq
```

## 5. Groq API Key Configuration

The Groq API key is used to connect the application with the language model.

Steps:
1. Create an account on Groq.
2. Generate a Groq API key.
3. Open Google Colab.
4. Navigate to the Secrets section.
5. Add a secret named `GROQ_API_KEY`.
6. Allow notebook access to the secret.

## 6. Prompt Engineering

Prompt engineering is the process of designing clear instructions to guide an AI model's responses.

In this project, a system prompt defines the role of the bakery assistant.

The prompt contains:
- Role: Friendly assistant for Sweet Crumbs Home Bakery.
- Facts: Bakery menu and prices.
- Rules: 24-hour advance ordering and eggless cake availability.
- Format: Responses under 50 words in English or Telugu.

## 7. JSON Handling

JSON (JavaScript Object Notation) is a lightweight data format used to store and exchange information.

In this project, JSON is used to store bakery menu details.

Example:

```python
MENU = {
    "plum cake": 500,
    "chocolate cake": 650,
    "cupcake": 80
}
```

The `json.dumps()` function converts the menu dictionary into a JSON-formatted string.

## 8. Python Functions

A function is a reusable block of code that performs a specific task.

The `get_price()` function calculates the total price based on the item and quantity.

```python
def get_price(item: str, qty: int = 1) -> int:
    return MENU[item.lower().strip()] * qty
```

Example:
- Item: Cupcake
- Quantity: 6
- Price per cupcake: ₹80
- Total price: ₹480

## 9. Python Decorators

A decorator is a function that modifies or extends the behaviour of another function without changing its original code.

In this project, the `log_call` decorator records the function name, arguments, and returned result.

It is applied to the `get_price()` function using:

```python
@log_call
def get_price(item: str, qty: int = 1) -> int:
    return MENU[item.lower().strip()] * qty
```

## 10. Conversation History

Conversation history helps the chatbot remember previous messages during a conversation.

In this project:
- A history list stores system, user, and assistant messages.
- The chatbot uses previous messages to maintain context.
- `MAX_TURNS = 8` limits the number of recent messages sent to the model.

## 11. Chatbot Implementation

The `chat()` function sends the user's message and recent conversation history to the Groq language model.

The model generates a response based on the system instructions and conversation context.

## 12. Error Handling

Error handling prevents the chatbot from stopping when an API problem occurs.

Two exceptions are handled:

- **RateLimitError:** Displays a message when API request limits are reached.
- **APIConnectionError:** Displays a message when the server cannot be reached.

## 13. Execution and Output

The program first calculates the total price of six cupcakes.

**Expected Output:**

```text
Total for 6 cupcakes: 480
```

After that, the chatbot starts a continuous conversation with the user.

Example:

```text
You: What is the price of chocolate cake?
Bot: Chocolate cake costs ₹650.

You: bye
Bot: Thank you for visiting Sweet Crumbs!
```

The exact chatbot responses may vary.

## 14. Learning Outcomes

- Learned how to write effective system prompts.
- Understood JSON data handling.
- Practiced Python functions and decorators.
- Learned to maintain conversation history.
- Understood Groq API integration.
- Learned basic API error handling.

## 15. Conclusion

This project provides practical experience in prompt engineering, JSON handling, and Python programming. It demonstrates how to build a conversational AI chatbot using the Groq API with conversation memory and basic error handling.
