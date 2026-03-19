# Business Requirements Document (BRD)
## Telegram AI Recipe Suggestion Bot

| Field        | Details                        |
|-------------|--------------------------------|
| **Version**  | 1.0                            |
| **Date**     | March 12, 2026                 |
| **Status**   | Draft                          |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Objectives](#2-business-objectives)
3. [Scope](#3-scope)
4. [Stakeholders](#4-stakeholders)
5. [Functional Requirements](#5-functional-requirements)
6. [Non-Functional Requirements](#6-non-functional-requirements)
7. [User Stories](#7-user-stories)
8. [Use Cases](#8-use-cases)
9. [Bot Conversation Flow](#9-bot-conversation-flow)
10. [Technical Constraints & Assumptions](#10-technical-constraints--assumptions)
11. [Out of Scope](#11-out-of-scope)
12. [Success Metrics](#12-success-metrics)
13. [Risks & Mitigations](#13-risks--mitigations)
14. [Glossary](#14-glossary)

---

## 1. Executive Summary

This document defines the business requirements for a Telegram-based AI chatbot that provides personalized recipe suggestions. The bot allows users to either input a list of available ingredients or specify their dietary preferences, cuisine preferences, and meal type — and receive tailored, step-by-step recipe recommendations powered by a large language model (LLM).

The bot aims to reduce the daily friction of meal planning, minimize food waste by utilizing on-hand ingredients, and cater to users with diverse dietary needs.

---

## 2. Business Objectives

| #  | Objective |
|----|-----------|
| BO-1 | Provide instant, AI-generated recipe suggestions within Telegram, requiring no external apps. |
| BO-2 | Reduce household food waste by helping users cook with ingredients they already have. |
| BO-3 | Support diverse dietary lifestyles (vegan, keto, gluten-free, halal, etc.). |
| BO-4 | Deliver an intuitive, conversational UX that requires no technical knowledge. |
| BO-5 | Build a scalable bot capable of handling a growing user base. |

---

## 3. Scope

### 3.1 In Scope

- Telegram bot interface (via BotFather).
- AI-powered recipe generation using an LLM API (e.g., OpenAI GPT-4, Google Gemini, or similar).
- Ingredient-based recipe suggestions.
- Preference-based recipe suggestions (cuisine type, meal type, dietary restrictions, cooking time).
- User preference profiles (saved dietary restrictions and cuisine preferences).
- Step-by-step recipe output including ingredients list and instructions.
- Basic conversation flow with guided menus using Telegram inline keyboards.
- Multi-language support (at minimum: English; optionally: Ukrainian, Spanish).

### 3.2 Out of Scope _(see Section 11 for details)_

- Nutritional/calorie tracking.
- Grocery shopping or e-commerce integrations.
- Image recognition for ingredient detection.
- Native mobile/web app.
- User-generated recipe submissions.

---

## 4. Stakeholders

| Role | Responsibility |
|------|----------------|
| Product Owner | Defines requirements, prioritizes features, signs off on deliverables. |
| Developer(s) | Implements the bot, integrates LLM API, deploys infrastructure. |
| End Users | Telegram users who interact with the bot for recipe suggestions. |
| LLM API Provider | Provides AI inference (e.g., OpenAI, Google, Anthropic). |
| Telegram Platform | Hosts and routes bot messages via Bot API. |

---

## 5. Functional Requirements

### 5.1 Onboarding & Setup

| ID     | Requirement |
|--------|-------------|
| FR-1.1 | The bot MUST greet new users with a welcome message explaining its capabilities. |
| FR-1.2 | The bot MUST present a main menu on `/start` with options: "Search by Ingredients", "Search by Preferences", "My Profile", "Help". |
| FR-1.3 | The bot MUST support the `/help` command explaining all available commands and usage. |

### 5.2 Ingredient-Based Recipe Search

| ID     | Requirement |
|--------|-------------|
| FR-2.1 | The bot MUST allow users to input a comma-separated list of available ingredients. |
| FR-2.2 | The bot MUST send the ingredient list to the LLM and return at least 3 relevant recipe suggestions. |
| FR-2.3 | Each suggestion MUST include: recipe name, estimated cooking time, difficulty level, and a short description. |
| FR-2.4 | The user MUST be able to select a recipe to receive the full step-by-step instructions and ingredient quantities. |
| FR-2.5 | The bot MUST handle partial ingredient matches (suggest recipes even if 1–2 extra ingredients are needed, flagging them clearly). |

### 5.3 Preference-Based Recipe Search

| ID     | Requirement |
|--------|-------------|
| FR-3.1 | The bot MUST prompt users to optionally specify: cuisine (Italian, Asian, Mexican, etc.), meal type (breakfast, lunch, dinner, snack, dessert), dietary restriction (vegan, vegetarian, keto, gluten-free, halal, kosher, none), and maximum cooking time. |
| FR-3.2 | All preference fields MUST be optional; defaults apply if skipped. |
| FR-3.3 | The bot MUST generate recipe suggestions matching the given preferences using the LLM. |
| FR-3.4 | At least 3 suggestions MUST be returned, each selectable for a detailed recipe view. |

### 5.4 User Profile

| ID     | Requirement |
|--------|-------------|
| FR-4.1 | The bot MUST allow users to save their default dietary restrictions and cuisine preferences to a persistent profile. |
| FR-4.2 | Saved preferences MUST be automatically applied as defaults in all future searches unless overridden per session. |
| FR-4.3 | Users MUST be able to view and update their profile at any time via the `/profile` command or main menu. |
| FR-4.4 | Users MUST be able to reset their profile to defaults. |

### 5.5 Recipe Detail View

| ID     | Requirement |
|--------|-------------|
| FR-5.1 | A detailed recipe view MUST include: recipe name, cuisine, meal type, difficulty, cooking time, full ingredient list with quantities, and numbered step-by-step instructions. |
| FR-5.2 | The bot MUST offer a "Get Another Recipe" button after displaying a recipe. |
| FR-5.3 | The bot MUST offer a "Save Recipe" button to bookmark the recipe in the user's favorites list. |
| FR-5.4 | The bot MUST allow users to view their saved/favorited recipes via `/favorites`. |

### 5.6 Conversation Control

| ID     | Requirement |
|--------|-------------|
| FR-6.1 | The bot MUST support `/cancel` to abort the current flow and return to the main menu. |
| FR-6.2 | The bot MUST handle unexpected or invalid inputs gracefully by prompting the user to clarify. |
| FR-6.3 | The bot MUST support inline keyboards for all multi-choice interactions to minimize free-text input errors. |

---

## 6. Non-Functional Requirements

| ID     | Category        | Requirement |
|--------|-----------------|-------------|
| NFR-1  | Performance     | The bot MUST respond to any user message within 5 seconds under normal load; AI-generated responses MUST complete within 15 seconds. |
| NFR-2  | Availability    | The bot MUST maintain 99.5% uptime, excluding scheduled maintenance. |
| NFR-3  | Scalability     | The system MUST support at least 1,000 concurrent users without degradation. |
| NFR-4  | Security        | User data (chat ID, preferences) MUST be stored encrypted at rest. No personally identifiable information (PII) beyond Telegram user ID and preferences shall be stored. |
| NFR-5  | Security        | LLM API keys MUST be stored in environment variables or a secrets manager; never hardcoded. |
| NFR-6  | Compliance      | The bot MUST comply with Telegram's Terms of Service and Bot API policies. |
| NFR-7  | Maintainability | Code MUST follow clean-code principles with modular architecture to allow easy LLM provider swapping. |
| NFR-8  | Reliability     | The bot MUST implement retry logic (max 3 attempts) for LLM API failures with user-facing error messages. |
| NFR-9  | Rate Limiting   | The bot MUST enforce per-user rate limiting (e.g., max 30 requests per hour) to prevent API abuse. |
| NFR-10 | Localization    | All user-facing strings MUST be externalized to support future language additions. |

---

## 7. User Stories

| ID    | As a...       | I want to...                                               | So that...                                           |
|-------|---------------|------------------------------------------------------------|------------------------------------------------------|
| US-1  | user          | input ingredients I have at home                           | I can find recipes without going grocery shopping.   |
| US-2  | user          | filter recipes by dietary restrictions                     | I receive only recipes suitable for my diet.         |
| US-3  | user          | filter recipes by cuisine type                             | I can explore food from specific cultures.           |
| US-4  | user          | see how long a recipe takes to cook                        | I can choose based on my available time.             |
| US-5  | user          | get step-by-step cooking instructions                      | I can follow the recipe easily without confusion.    |
| US-6  | user          | save my dietary preferences once                           | I don't have to specify them every search session.   |
| US-7  | user          | bookmark favorite recipes                                  | I can quickly access them later.                     |
| US-8  | user          | ask for another recipe suggestion                          | I have alternatives if I dislike the first option.   |
| US-9  | user          | use the bot entirely via buttons                           | I can navigate it easily without typing commands.    |
| US-10 | user          | receive the bot's messages in my language                  | I can use the bot comfortably in my native language. |

---

## 8. Use Cases

### UC-1: Search by Ingredients

**Actor:** User  
**Precondition:** User has started the bot.  
**Main Flow:**
1. User selects "Search by Ingredients" from the main menu.
2. Bot prompts: "Please enter your ingredients separated by commas (e.g., chicken, garlic, lemon)."
3. User inputs ingredients.
4. Bot sends request to LLM with ingredient list and user's saved dietary profile.
5. Bot displays 3 recipe title cards with name, time, and difficulty.
6. User taps a recipe card.
7. Bot displays full recipe details.
8. User taps "Get Another Recipe" or "Back to Menu."

**Alternative Flow (A1 — No suitable recipes found):**  
- Step 5a: Bot informs the user no strong matches were found and offers to relax constraints or try different ingredients.

---

### UC-2: Search by Preferences

**Actor:** User  
**Precondition:** User has started the bot.  
**Main Flow:**
1. User selects "Search by Preferences" from the main menu.
2. Bot prompts for cuisine type (inline keyboard).
3. Bot prompts for meal type (inline keyboard).
4. Bot prompts for dietary restriction (inline keyboard, pre-selected from profile if set).
5. Bot prompts for maximum cooking time (inline keyboard: <15 min, <30 min, <1 hr, Any).
6. Bot sends combined preferences to LLM.
7. Bot displays 3 recipe title cards.
8. User selects a recipe; bot shows full details.

---

### UC-3: Manage User Profile

**Actor:** User  
**Main Flow:**
1. User sends `/profile` or selects "My Profile."
2. Bot displays current saved preferences.
3. User selects "Edit Preferences."
4. Bot guides through updating dietary restrictions and cuisine preferences.
5. Bot confirms: "Your profile has been updated."

---

### UC-4: View Saved Recipes

**Actor:** User  
**Main Flow:**
1. User sends `/favorites`.
2. Bot lists bookmarked recipes by name.
3. User taps a recipe name.
4. Bot displays the full cached recipe details.

---

## 9. Bot Conversation Flow

```
/start
  └── Welcome Message
        ├── [Search by Ingredients]
        │     └── "Enter ingredients..." → AI Processing → Recipe Cards → Recipe Detail
        │                                                                       ├── [Get Another Recipe]
        │                                                                       ├── [Save Recipe]
        │                                                                       └── [Back to Menu]
        ├── [Search by Preferences]
        │     └── Select Cuisine → Select Meal Type → Select Diet → Select Time
        │           └── AI Processing → Recipe Cards → Recipe Detail
        ├── [My Profile]
        │     └── View / Edit Preferences → Confirm Update
        ├── [My Favorites]
        │     └── List Saved Recipes → Recipe Detail
        └── [Help]
              └── Command Reference

/cancel → Return to Main Menu (from any state)
```

---

## 10. Technical Constraints & Assumptions

| # | Constraint / Assumption |
|---|-------------------------|
| C-1 | The bot will be built using Python with the `python-telegram-bot` library (v20+) or Node.js with `telegraf`. |
| C-2 | The AI backend will use an LLM API (OpenAI GPT-4o or equivalent); the integration must be abstracted to allow provider swaps. |
| C-3 | User data (preferences, favorites) will be persisted in a lightweight database (e.g., SQLite for MVP, PostgreSQL for production). |
| C-4 | The bot will be deployed on a cloud server (e.g., AWS EC2, Railway, Render, or a VPS) with webhook or long-polling support. |
| C-5 | Telegram imposes a 4096-character limit per message; long recipes must be split across multiple messages. |
| C-6 | The LLM must be prompted with structured system instructions to always return recipes in a consistent, parseable format. |
| C-7 | All LLM prompts MUST include a safety instruction to refuse generating content that is harmful or inappropriate. |
| C-8 | Internet access is required for both the bot server and the LLM API endpoint. |

---

## 11. Out of Scope

| # | Item | Reason |
|---|------|--------|
| OOS-1 | Calorie and macro-nutrient tracking | Adds complexity; considered for v2. |
| OOS-2 | Image-based ingredient recognition | Requires computer vision integration; out of MVP scope. |
| OOS-3 | E-commerce / grocery delivery integration | Third-party partnership needed; out of MVP scope. |
| OOS-4 | Web or mobile app | Bot-first strategy for MVP. |
| OOS-5 | User-submitted or community recipes | Content moderation complexity; future feature. |
| OOS-6 | Social features (sharing, rating) | Out of MVP scope. |

---

## 12. Success Metrics

| Metric | Target (3 months post-launch) |
|--------|-------------------------------|
| Monthly Active Users (MAU) | ≥ 500 users |
| User Retention (Week 2) | ≥ 35% return rate |
| Average Session Length | ≥ 2 recipe searches per session |
| Recipe Satisfaction Rate | ≥ 80% positive feedback (thumbs up / no "Get Another Recipe" clicks) |
| Bot Response Time (P95) | < 10 seconds for AI responses |
| Profile Setup Rate | ≥ 40% of users set at least one preference |

---

## 13. Risks & Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|------------|
| R-1 | LLM API outage causes bot downtime | Medium | High | Implement fallback error messages; consider a secondary LLM provider. |
| R-2 | LLM generates inaccurate or unsafe recipes | Low | High | Use strict system prompts; add a disclaimer in every recipe output. |
| R-3 | High API token costs at scale | Medium | Medium | Cache common recipe results; implement per-user rate limiting. |
| R-4 | Telegram API rate limits triggered | Low | Medium | Implement message queuing and respect Telegram's 30 msg/sec per chat limit. |
| R-5 | User data breach | Low | High | Encrypt data at rest; minimize stored PII; conduct security review before launch. |
| R-6 | Low user adoption | Medium | Medium | Promote via social media; ensure smooth onboarding flow. |

---

## 14. Glossary

| Term | Definition |
|------|------------|
| **BRD** | Business Requirements Document — defines what a product must do from a business perspective. |
| **LLM** | Large Language Model — AI model used to generate natural language content (e.g., GPT-4o). |
| **Inline Keyboard** | Telegram UI element: buttons rendered below a bot message. |
| **Webhook** | HTTP callback method for Telegram to push updates to the bot server in real time. |
| **Long Polling** | Alternative to webhooks; the bot repeatedly requests updates from Telegram's API. |
| **MVP** | Minimum Viable Product — the first releasable version with core features only. |
| **PII** | Personally Identifiable Information — any data that can identify a specific individual. |
| **MAU** | Monthly Active Users — number of unique users who interact with the bot in a 30-day window. |

---

*End of Document — Version 1.0*
