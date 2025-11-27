## How to Run

To run the application, follow these steps:

1.  **Initialize Go Modules:**
    ```bash
    go mod tidy
    ```
2.  **Configure Environment Variables:**
    Set up the necessary environment variables for the application. (Specific variables will depend on your project's requirements.)
3.  **Run the Agent:**
    *   To run the agent without the web interface:
        ```bash
        go run agent.go
        ```
    *   To run the agent with the web interface:
        ```bash
        go run agent.go web api webui
        ```
