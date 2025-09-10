# Project Workflow Breakdown
In this project we are creating a simple agent and  using Gradio as an MCP Client to connect to an MCP server.

## 1. Importing Libraries
        Gradio -> Used for lightweight UI(Chat interface)

        InferenceClientModel --> A wrapper that lets the agent call hugging face endpoints(LLMs)

        CodeAgent --> The Core "reasoning +execution engine" that coordinates model+tools

        MCPClient --> Connect to the remote MCP Server(in this case hosted in Hugging Face) and retrieves available tools.

## 2. Setting up Model and Agent
        CodeAgent --> This is the brain of this agent
        It takes: tools--> all the functions exposed y thr MCP server
        
        model --> reasoning LLM(here its InferenceClientModel using HF API)

        authorized imports --> allows the agent to safely use extra libraries like json for parsing, base64 for encoding etc.

## 3. Building the chat ui

        gr.ChatInterface --> creates a chatbot like interface.
        fn --> callback function. agent.run(message) -> passes the msg into the agent
        examples --> predefined quaries for easy testing

        run demo.launch() ---> start Gradio app( a browser based chatbot connected to the agent + MCP tools)

## Workflow summary:
    Connect to MCP server --> get tools
    Wrap LLM with InferenceClientModel
    Build a CodeAgent (LLM + Tools)
    Wrap it into Gradio Chat UI
    Launch --> Chat with agent 
    --> Decide which tool to call from MCP server
    --> Run tools and return result.



