# Day 4 – Tools, Pydantic and Google Sheets

## 1. Introduction

This project demonstrates how to build an AI-powered bakery order assistant using Groq API, LangChain, Python tools, Pydantic, and Google Sheets.

The AI assistant can check bakery opening hours, calculate cake prices, collect customer order details, and save confirmed orders directly into Google Sheets.

## 2. Objective

- To understand how tools work in AI agents.
- To integrate tools with LangChain.
- To learn Pydantic data validation.
- To connect Python applications with Google Sheets.
- To calculate cake prices automatically.
- To save customer orders using an AI agent.

## 3. Technologies Used

- Python
- Google Colab
- Groq API
- LangChain
- GPT-OSS 20B
- Pydantic
- Google Sheets
- Gspread

## 4. Installation and Requirements

Install the required libraries:

```python
!pip install -q langchain langchain-groq gspread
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

## 6. Initializing the LLM

The `ChatGroq` class is used to initialize the Groq language model.

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-20b",
    temperature=0.2,
    max_retries=3
)
```

## 7. Introduction to AI Agent Tools

Tools allow an AI agent to perform specific tasks using external functions.

In this project, three tools are created:

- **get_price():** Calculates the total price of bakery items.
- **is_open():** Checks the bakery's opening hours.
- **log_order():** Saves customer orders into Google Sheets.

These tools help the AI assistant perform tasks instead of only generating text responses.

## 8. Pydantic Data Validation

Pydantic is a Python library used to validate data based on predefined rules.

In this project, the `Order` class defines the required customer order details.

The order contains:

- Customer name
- Cake item
- Quantity
- Pickup date
- Eggless preference

The quantity must be at least 1, and the cake item must match one of the available menu items.

## 9. Creating Python Tools

### 9.1 Get Price Tool

The `get_price()` tool calculates the total cost of a selected bakery item.

**Menu:**

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

Example:

```python
get_price("chocolate cake", 2)
```

Output:

```text
2 x chocolate cake = Rs 1300
```

### 9.2 Is Open Tool

The `is_open()` tool checks the bakery's opening hours for a particular day.

**Opening Hours:**

- Monday to Saturday: 9 AM to 8 PM
- Sunday: 10 AM to 6 PM

Example:

```python
is_open("sunday")
```

Output:

```text
Open 10 am to 6 pm on sunday.
```

### 9.3 Log Order Tool

The `log_order()` tool saves confirmed customer orders into Google Sheets.

It collects:
- Customer name
- Cake item
- Quantity
- Pickup date
- Eggless preference

It calculates the total price and stores the order details in the spreadsheet.

## 10. Google Sheets Integration

Google Sheets is used to store customer order information.

In this project:
1. Google authentication is performed.
2. The Gspread library connects to Google Sheets.
3. A spreadsheet named `Sweet Crumbs Orders` is created.
4. Column headings are added.
5. Confirmed customer orders are saved as new rows.

The spreadsheet stores the following columns:

| Name | Item | Quantity | Date | Eggless | Total |
|---|---|---|---|---|---|

## 11. Creating an AI Agent

The `create_agent()` function is used to create an AI agent with the Groq language model and available tools.

The agent can:
- Understand customer questions.
- Select the appropriate tool.
- Calculate prices.
- Check opening hours.
- Save confirmed orders.

## 12. System Prompt and Instructions

The system prompt defines the role and behaviour of the bakery assistant.

**Rules:**
- Orders require 24 hours' notice.
- All cakes have eggless versions.
- Always use `get_price` for prices.
- Always use `is_open` for opening hours.
- Collect all required details before saving an order.
- Read back the saved order with its total.
- Never promise delivery times or places.
- Respond politely in English or Telugu.

## 13. Conversation History

Conversation history helps the AI agent remember previous customer messages.

A list named `history` stores the conversation messages.

The `chat()` function:
1. Accepts the customer's message.
2. Sends the message along with previous conversation history to the agent.
3. Allows the agent to use the available tools.
4. Stores the updated conversation history.
5. Returns the final response.

## 14. Execution and Output

### Example 1: Checking Opening Hours and Price

**Input:**

```text
Are you open on Sunday?
How much are 2 chocolate cakes?
```

**Expected Result:**

- Sunday opening hours: 10 AM to 6 PM.
- Two chocolate cakes: ₹1,300.

### Example 2: Booking a Cake Order

**Input:**

```text
I'm Ravi. Please book 2 eggless
chocolate cakes for 24 Dec.
```

**Expected Result:**

The agent collects the order details, calculates the total price, validates the order, and saves it to Google Sheets.

The total amount is ₹1,300.

## 15. Error Handling

The `try-except` block handles errors during agent execution.

If an error occurs, the chatbot displays a friendly message instead of stopping unexpectedly.

Pydantic validation also helps identify incorrect order details before saving them.

## 16. Learning Outcomes

- Understood how AI agent tools work.
- Learned to create custom Python tools.
- Practiced Pydantic data validation.
- Integrated Google Sheets using Gspread.
- Learned how to save customer orders automatically.
- Understood tool selection by AI agents.
- Implemented conversation history and error handling.

## 17. Conclusion

This project provides practical experience in developing an AI agent using Groq and LangChain. It demonstrates how an AI assistant can use Python tools, validate customer information using Pydantic, and store confirmed orders in Google Sheets.

## 18. Project Structure

```text
Day-04/
│
├── Task04.py
└── README.md
```
