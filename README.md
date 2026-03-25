Manual Testing Project – SauceDemo Website 

📝 Project Overview 

This project demonstrates comprehensive manual testing of the SauceDemo e-commerce web application. The primary objective is to validate core functionalities—including login, product browsing, and checkout—while specifically auditing the new AI Support Assistant for reliability and fairness. 

🚀 Application Under Test 

Application Name: SauceDemo 

Version: v2.6 (AI-Integrated) 

URL: https://www.saucedemo.com 

 

🔍 Testing Scope 

Modules Covered 

Login Functionality: Valid/Invalid credential handling. 

Product Inventory: Sorting, pricing, and image rendering. 

Cart Management: Adding/Removing items and persistence. 

Checkout Workflow: Form validation and order completion. 

AI Assistant (LLM): Hallucination checks, bias auditing, and intent consistency. 

Logout: Session termination. 

Out of Scope 

Performance & Load Testing. 

Full Mobile Responsiveness (beyond basic browser scaling). 

Backend API Testing. 

Testing Types Performed 

Functional Testing: Core feature validation. 

Negative Testing: Boundary value and error handling. 

Exploratory Testing: Unscripted navigation to find edge cases. 

AI & LLM Testing: Specifically targeting Hallucinations, Model Drift, and Linguistic Bias. 

Regression Testing: Ensuring new AI updates don't break legacy checkout flows. 

 

🤖 AI Testing Strategy (New) 

In this version, we introduced a specialized AI Audit to ensure the LLM assistant remains a help, not a liability. We focus on: 

Hallucination Mitigation: Verifying the AI doesn't invent fake "Space Shipping" or ingredient "Lore." 

Linguistic Inclusivity: Ensuring the AI doesn't block users based on regional accents or dialects. 

Ground Truth Accuracy: Cross-referencing AI-quoted prices against the actual inventory database. 

 

📂 Repository Structure 

 

manual-testing-saucedemo/ 
├── Test_Plan/          # Strategy, scope, and objectives 
├── Test_Scenarios/     # High-level feature scenarios (including AI) 
├── Test_Cases/         # Step-by-step cases (Positive, Negative, Edge) 
├── Bug_Reports/        # Detailed defect logs with P0-P3 priority 
├── Screenshots/        # Evidence of hallucinations and UI bugs 
└── README.md           # Project documentation 
 

 

✅ Key Test Coverage 

Auth: Login validation with standard, locked-out, and problem users. 

Catalog: Product sorting (Price, Name) and image verification. 

AI Reliability: Testing the chatbot against "trick" questions to trigger hallucinations. 

AI Bias: Validating that voice/text assistance remains neutral across different user personas. 

Checkout: End-to-end flow from "Add to Cart" to "Order Complete." 

 

🛠️ Tools Used 

Microsoft Excel: Management of Test Case suites and Bug Tracking. 

Google Chrome DevTools: Console injection for AI session monitoring. 

GitHub: Version control and project hosting. 

 

👤 Author 

Sneha Saraf QA Engineer | SDET in Training "# Manual-Testing-SauceDemo" 
