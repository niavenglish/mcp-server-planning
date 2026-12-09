# MCP Server Planning Document

**Name:** Nia English

**Project Name:** Book Search and Reading List Application

## A. Underlying API Selection
## A. Underlying API Selection

For this assignment, I decided to continue using the Open Library API from my previous RESTful API planning assignment. This API allows users to search for books and retrieve information such as the title, author, and publication year.

The purpose of my application is to allow users to search for books and manage their personal reading lists. I think this API is a good fit for AI integration because users could simply ask the AI to find a book, add it to their reading list, or update their reading progress instead of manually completing these tasks.

I plan to use an MCP server to connect the AI model to my Flask RESTful API. Open Library will provide the book information, while SQLite will store and manage the user's reading list.

### RESTful API Endpoints

In my previous assignment, I included GET, POST, and DELETE operations. For this assignment, I will extend my API by including PUT so that users can also update existing records. This will allow my application to support all four CRUD operations.

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/books/search?q={query}` | GET | Search for books |
| `/api/reading-list` | GET | Retrieve all saved books |
| `/api/reading-list/{id}` | GET | Retrieve a specific saved book |
| `/api/reading-list` | POST | Add a book to the reading list |
| `/api/reading-list/{id}` | PUT | Update a saved book |
| `/api/reading-list/{id}` | DELETE | Remove a saved book |

The Flask API will retrieve external book information using the following URL:

`https://openlibrary.org/search.json?q={query}`

### Resource Identification

Each saved book will have a unique database ID. This will allow the application to identify which book the user wants to retrieve, update, or delete. I will also store the Open Library ID to identify the original book from the public API.

### Statelessness

Each request will contain all the information needed to complete an operation without depending on a previous request.

For example, if a user wants to update their reading progress, the PUT request must include the book ID and the complete updated book information. Although the reading list will be stored in SQLite, the server will not need to remember previous conversations with the AI.

### HTTP Response Codes

- 200: Successful request
- 201: Book successfully added
- 204: Book successfully deleted
- 400: Invalid or missing information
- 404: Book not found
- 500: Internal server error
- 502: External API error

## B. MCP Capability Mapping
## B. MCP Capability Mapping

For my application, I plan to use three main MCP capabilities: tools, resources, and prompts. These will allow the AI model to interact with my RESTful API without having to create HTTP requests on its own.

### Tools (@mcp.tool)

The tools will allow the AI model to perform different operations based on what the user is requesting. Each tool will have specific parameters that must be provided before the operation can be completed.

| Tool Name | Input Parameters | Return Type | REST Method |
| --- | --- | --- | --- |
| search_books | query (string) | Dictionary containing search results | GET |
| get_reading_list | None | List of saved books | GET |
| get_book | book_id (integer) | Book object | GET |
| add_book | title, author, open_library_id, status (strings) | Created book object | POST |
| update_book | book_id (integer), title, author, open_library_id, status (strings) | Updated book object | PUT |
| delete_book | book_id (integer) | Confirmation message | DELETE |

For example, if a user asks the AI to find books about cybersecurity, the AI can use the search_books tool and pass cybersecurity as the search query.

### Resources (@mcp.resource)

Resources will allow the AI model to access information without making changes to the database. These resources will be connected to GET endpoints in my RESTful API.

| Resource URI | Purpose | REST Endpoint |
| --- | --- | --- |
| `readinglist://books` | View the reading list | GET /api/reading-list |
| `readinglist://books/{book_id}` | View a specific saved book | GET /api/reading-list/{id} |
| `openlibrary://search/{query}` | View book search results | GET /api/books/search?q={query} |

Each resource will have a URI that identifies the information being requested. For example, readinglist://books/5 will retrieve the saved book with an ID of 5.

### Prompts (@mcp.prompt)

I will use prompts to help guide the conversation between the user and the AI model. This will help the AI collect the correct information before using a tool.

| Prompt Name | Parameters | Purpose |
| --- | --- | --- |
| book_search | query | Help users search for books |
| add_to_reading_list | title, author, open_library_id, status | Collect information needed to save a book |
| update_reading_progress | book_id, status | Collect information needed to update reading progress |
| remove_from_reading_list | book_id | Confirm which book the user wants to remove |

For example, if a user wants to update their reading progress, the prompt will guide the AI in identifying the book and collecting the new reading status. The AI will retrieve the existing book information before submitting the complete updated record.

The prompts themselves will not make changes to the database.

### JSON-RPC Communication

I plan to use JSON-RPC 2.0 for communication between the MCP client and MCP server. This will allow the client to send requests using a standard format that includes a method, request ID, and parameters.

Below is an example of a request to search for books:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
        "name": "search_books",
        "arguments": {
            "query": "Python programming"
        }
    }
}
```

The MCP server will receive this request, validate the information, and communicate with the Flask API to retrieve the results.

The client can also discover available capabilities using methods such as tools/list, resources/list, resources/templates/list, and prompts/list.

### Transport Method

For this project, I chose to use standard input and output (stdio) as my transport method because the application will initially be developed and tested locally.

The MCP client and server will exchange JSON-RPC messages through stdio, while the MCP server will use HTTP requests to communicate with the Flask API.

If I decide to expand the application in the future, I could consider using Streamable HTTP for remote access.


## C. Interaction Data Flow
## C. Interaction Data Flow

The MCP server will act as a middleman between the AI model and my RESTful API. It will make sure the information provided by the AI is valid before sending a request to the Flask API.

### Communication Process

The following steps explain how the different parts of my application will communicate:

1. The user submits a request to the AI model.
2. The AI identifies which MCP tool is needed.
3. The MCP client sends a JSON-RPC request to the MCP server.
4. The MCP server validates the information provided.
5. The MCP server sends an HTTP request to the Flask API.
6. The Flask API retrieves information from Open Library or accesses the SQLite database.
7. The Flask API returns a JSON response to the MCP server.
8. The MCP server returns the results to the MCP client.
9. The AI presents the results to the user.

### Asynchronous HTTP Requests

I plan to use the HTTPX library to handle asynchronous HTTP requests. This will allow the MCP server to wait for a response from the RESTful API without blocking other asynchronous operations.

I will use async and await within my tool functions to handle these requests.

### MCP Tool Implementation

Below is an example of how I plan to implement the search_books tool.

```python
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.exceptions import ToolError
from pydantic import Field
from typing import Annotated
import httpx

mcp = FastMCP("Book Reading List Server")

BASE_URL = "http://127.0.0.1:5000/api"


@mcp.tool()
async def search_books(
    query: Annotated[str, Field(min_length=1, max_length=200)]
) -> dict:
    """Search for books by title, author, or keyword."""

    query = query.strip()

    if not query:
        raise ToolError("Please enter a valid search query.")

    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(
                f"{BASE_URL}/books/search",
                params={"q": query}
            )

            response.raise_for_status()

            return {
                "status": "success",
                "data": response.json()
            }

    except httpx.HTTPStatusError as error:
        if error.response.status_code >= 500:
            raise ToolError(
                "The book service is temporarily unavailable. "
                "Please try again later."
            ) from error

        raise ToolError(
            f"Request failed with status "
            f"{error.response.status_code}."
        ) from error

    except httpx.RequestError as error:
        raise ToolError(
            "Unable to connect to the REST API."
        ) from error

    except ValueError as error:
        raise ToolError(
            "The API returned an invalid JSON response."
        ) from error


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

The @mcp.tool() decorator allows the AI to discover and use the search_books function. The function description explains what the tool does, and the parameter schema identifies what type of information is required.

In this example, the tool sends a GET request to my Flask API, which will then retrieve the book information from Open Library.

### Statelessness

Each tool will operate independently. For example, every time the search_books tool is called, a search query must be provided.

The MCP server will not depend on previous requests or conversations to complete an operation. However, the SQLite database will continue to store the user's reading-list information.

### Data Validation

Before sending a request to the RESTful API, the MCP server will validate the information provided by the AI.

Some of the validation requirements will include:

- Book IDs must be positive integers.
- Book titles and search queries cannot be empty.
- Required parameters must be provided.
- Reading status must match an accepted value.
- Invalid or unexpected parameters must be rejected.

I will also include validation within the Flask API to prevent incorrect information from being stored in the database.

### JSON Response Formatting

The RESTful API will return information in JSON format. The MCP server will organize this information into a structured result that the AI can understand.

Below is an example of what a successful tool result could look like:

```json
{
    "status": "success",
    "data": {
        "books": [
            {
                "title": "Python Crash Course",
                "author": "Eric Matthes",
                "publication_year": 2015
            }
        ]
    }
}
```

The MCP SDK will handle the protocol-level response formatting. Instead of displaying the raw JSON to the user, the AI can summarize the information in a way that is easier to understand.

### Error Handling

I plan to include error handling so that the AI can provide helpful feedback when something goes wrong.

For example, if the Flask API returns a 500 Internal Server Error, the MCP server will return the following message as a tool execution error:

"The book service is temporarily unavailable. Please try again later."

This will allow the AI to explain the issue to the user without exposing sensitive database information or unnecessary technical details.


## D. Prompt Context and Parameter Extraction
## D. Prompt Context and Parameter Extraction

Instead of requiring users to fill out a traditional form, I plan to use MCP prompts to help collect information through natural language. This will make it easier for users to interact with my application.

For example, a user may ask the AI to add a book to their reading list. If the user only provides the book title, the AI can search for the book, confirm the correct author, and ask the user about their reading status before calling the add_book tool.

### Parameter Extraction

The AI model will identify the necessary information based on the user's request. If any required information is missing, the AI will ask the user for clarification before continuing.

For example:

User: "Mark Atomic Habits as completed."

The AI will:

1. Search the user's reading list for Atomic Habits.
2. Identify the book's unique database ID.
3. Extract the new reading status as "Completed."
4. Retrieve the remaining book information.
5. Confirm the requested change with the user.
6. Call the update_book tool with the required parameters.

### Parameter Validation

I plan to use Pydantic to validate the information before sending it to the RESTful API.

| Parameter | Validation Requirement |
| --- | --- |
| book_id | Must be a positive integer |
| title | Must be a non-empty string |
| author | Must be a non-empty string |
| open_library_id | Must be a valid Open Library book identifier |
| status | Must be Want to Read, Currently Reading, or Completed |
| query | Must contain between 1 and 200 characters |

If the information does not meet these requirements, the MCP server will reject the request before it reaches the RESTful API.

### Prompt Implementation

Below is an example of how I plan to define a prompt for updating a user's reading progress.

```python
@mcp.prompt()
def update_reading_progress(
    book_id: str,
    status: str
) -> str:
    return (
        f"Retrieve the saved book with ID {book_id}. "
        f"Confirm that the user wants to change its "
        f"reading status to {status}. "
        "After confirmation, use the update_book tool "
        "with the complete updated book information."
    )
```

This prompt will guide the AI through the process of updating a book without directly making changes to the database. The update_book tool will validate the book ID, reading status, and remaining information before sending the PUT request.

### Error Handling

If the AI provides incorrect or missing information, the MCP server will return an error message that explains what needs to be corrected.

For example:

- Invalid book ID: "Please provide a positive book ID."
- Invalid reading status: "Please select Want to Read, Currently Reading, or Completed."
- Missing title: "A book title is required."
- Book not found: "The requested book could not be found in your reading list."

This will allow the AI to ask the user for the correct information instead of continuing with an invalid request.

### Resource Safety and Separation of Concerns

I plan to keep the responsibilities of tools, resources, and prompts separate to prevent unwanted changes to the database.

Prompts will only guide the conversation and help collect information. Resources will provide read-only access through GET requests. Tools will be responsible for retrieving information or performing POST, PUT, and DELETE operations.

Before adding, updating, or deleting a book, the AI will ask the user to confirm the action. The MCP server and RESTful API will also validate the request and enforce access permissions before making changes.

I will use predefined API endpoints and parameterized SQL queries to prevent unauthorized database access and SQL injection. The AI will not have direct access to the SQLite database.

If the application is expanded to support multiple users, I will also implement authentication and verify that each user can only access their own reading list.


## E. Technology Stack
## E. Technology Stack

For this project, I plan to continue using some of the same technologies from my previous RESTful API assignment while introducing additional libraries to support MCP integration.

| Technology | Purpose |
| --- | --- |
| Python | Main programming language for developing the application |
| Flask | Framework for developing the RESTful API |
| MCP Python SDK (FastMCP) | Developing the MCP server and defining tools, resources, and prompts |
| HTTPX | Handling asynchronous HTTP requests between the MCP server and Flask API |
| Pydantic | Validating input parameters and data types |
| SQLite | Storing and managing the user's reading list |
| Open Library API | Retrieving public book information |
| JSON | Exchanging data between different parts of the application |
| JSON-RPC 2.0 | Communication between the MCP client and server |
| stdio | Transport method for local MCP communication |
| Pytest | Testing functions, validation, and error handling |
| MCP Inspector | Testing MCP tools, resources, and prompts |
| Visual Studio Code | Writing and managing the application code |
| GitHub | Version control and project documentation |

I chose Python and Flask because I have experience using both throughout this course. I also decided to use SQLite because my application does not require a large or complex database.

FastMCP will help simplify the process of creating the MCP server, while HTTPX will allow me to make asynchronous HTTP requests. Pydantic will help ensure that the information provided by the AI meets the requirements before it reaches the RESTful API.

I believe these technologies will work well together while keeping the application simple enough to develop, test, and maintain.


## F. Implementation Steps
## F. Implementation Steps

To develop my MCP server, I plan to break the process down into several steps. This will help me stay organized and identify any issues before moving on to the next stage of development.

### Step 1: Project Setup

I will create a project folder in Visual Studio Code and set up a Python virtual environment. I will then install the required libraries, including Flask, the MCP Python SDK, HTTPX, Pydantic, and Pytest.

I will also create separate Python files for my Flask API, MCP server, database, and testing.

### Step 2: Extend the RESTful API

I will build upon my previous RESTful API design by including all four CRUD operations. I will connect the Flask API to Open Library for book searches and use SQLite to store the user's reading list.

Before connecting the MCP server, I will test each endpoint to make sure it returns the expected response.

### Step 3: Implement MCP Tools

I will use the @mcp.tool() decorator to create the functions needed to search, retrieve, add, update, and delete books.

Each tool will use HTTPX to communicate with the appropriate RESTful API endpoint. I will also include input validation and error handling within each function.

### Step 4: Define MCP Resources

I will use the @mcp.resource() decorator to provide read-only access to book information and saved reading lists.

The resources will retrieve current information through GET requests. I may also temporarily cache public book search results to reduce repeated requests to Open Library. Personal reading-list information will be retrieved directly from the RESTful API to avoid displaying outdated information.

### Step 5: Create MCP Prompts

I will use the @mcp.prompt() decorator to create templates that help the AI collect the information needed from users.

These prompts will guide users through searching for books, adding books to their reading lists, updating their reading progress, and removing books.

### Step 6: Integration Testing

Once the MCP server is connected to the RESTful API, I will use MCP Inspector to test the communication between the MCP client and server. I will also use Pytest to test individual functions, input validation, and error handling.

Some of the test cases I plan to include are:

| Test Case | Expected Result |
| --- | --- |
| Search for a valid book title | Matching books are returned |
| Submit an empty search query | A validation error is returned |
| Add a book with valid information | The book is saved successfully |
| Retrieve a saved book | The correct book information is returned |
| Update a book's reading status | The record is updated successfully |
| Submit an invalid reading status | The request is rejected |
| Delete a saved book | The book is removed successfully |
| Request a book that does not exist | A book not found error is returned |
| RESTful API returns a 500 error | A user-friendly error message is returned |
| Attempt to modify data through a resource | No database changes are made |

### Step 7: Deployment

I plan to initially run the Flask API and MCP server locally. The MCP client will launch the MCP server using the stdio transport method.

If I decide to make the application available remotely in the future, I will consider using Streamable HTTP and implementing authentication, HTTPS, and access controls to protect user information.

### Step 8: Final Review and Documentation

Before completing the project, I will review the code, test results, and documentation to make sure everything works as expected.

I will document the available tools, resource URIs, prompts, required parameters, return types, and error messages. This documentation will serve as the server contract and explain how an MCP client should interact with my application.

I will also include instructions in the GitHub repository explaining how to install the required libraries, start the application, and test the MCP server.


## Conclusion
## Conclusion

This assignment helped me better understand how MCP can connect an AI model to an existing RESTful application. By building upon my previous Book Search and Reading List Application, I was able to explore how users could interact with an application through natural language instead of a traditional user interface.

I also gained a better understanding of the importance of input validation, statelessness, error handling, and data security when connecting AI to external systems.

Overall, I believe MCP can make applications more accessible and easier to interact with while still maintaining control over how information is retrieved and modified.

