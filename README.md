# Survival LLM Uncensored — with chat history

Survival LLM Uncensored is an adaptation of Survival LLM for local, offline use. It lets people choose compatible local models, including uncensored models, add their own information, and keep chat history.

## Why I built it

I wanted people to have access to uncensored models in an emergency, without guardrails limiting the answers they can get. I also wanted people to be able to preload information and keep a history of their conversations. In a true emergency, having to search again and wait for the LLM to process could be a safety issue. Saved chats let people revisit earlier answers.

I had already been using Qwen4-35B-A3B-Uncensored-AD (Q4_K_M) and SC117's Qwen4-35B-A3B-abliterated UD (Q2_K_XL) in LM Studio. I wanted to use them in a standalone app with focused articles and information from the Survival LLM reference library.

## What it does

Choose a compatible local model, search an offline reference library and read sources, add your own files, and save and reopen chats locally. Once set up with a model and reference library, it is designed to work without internet.

AI answers can be wrong. Check the cited sources.

## Credit

Adapted by Hatfield from Survival LLM by Ronny Fernandez. Thank you to Ronny for building the original system and reference library.

## Status

This repository is being prepared. The app and setup instructions have not yet been published here.

## Screenshots

### Home
![Survival LLM Uncensored home screen](https://raw.githubusercontent.com/DarkGHub/survival-llm-uncensored-with-chat-history/main/home.png)

### Chat history
![Chat history](https://raw.githubusercontent.com/DarkGHub/survival-llm-uncensored-with-chat-history/main/history.png?v=2)

### AI models
![AI models](https://raw.githubusercontent.com/DarkGHub/survival-llm-uncensored-with-chat-history/main/models.png)
