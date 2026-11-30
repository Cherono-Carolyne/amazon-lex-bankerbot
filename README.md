# BankerBot: Automated Conversational AI Infrastructure with Amazon Lex V2

Successfully designed, configured, and tested a multi-stage conversational AI chatbot framework (BankerBot*) using Amazon Lex V2 within the AWS Management Console to simulate and automate enterprise financial transactions and data validation workflows as a personal development project. 

This project was completed as an end-to-end development series, shifting from manual console configurations to fully automated Infrastructure-as-Code (IaC) deployment.

## Project Phases & Milestones

Part 1: Build Your First Chatbot with Amazon Lex
Initiated core BankerBot architecture. Mapped foundational user intent pathways to kickstart the project.

Part 2: Add Custom Slots to Your Lex Chatbot
   Built specialized custom slot types. Captured precise user parameters needed for financial transactions.
   
Part 3: Connect Your Lex Chatbot to Lambda
   Integrated serverless AWS Lambda backend logic. Enabled dynamic data validation and fulfillment workflows.
   
Part 4: Save User Info with Your Lex Chatbot
Configured `contextCheckBalance` tags to pass attributes like `dateOfBirth` natively between intents without forcing user repetition. Tested session security by modifying context expiry limitations down to 1 turn.

  <p align="center">
    <img src="images/context-expiry-config.png" alt="Context Expiry Settings" width="600"/>
    <br>
    <em>Figure 1: Customizing context validation expiry down to 1 turn / 5 seconds to test session data lifecycle parameters.</em>
  </p>

Part 5: Build Complex Conversations with Multiple Slots
   Developed a `TransferFunds` intent using a visual builder to manage distinct slots and confirmation prompts. Automated deployment via AWS CloudFormation and resolved Lambda resource policy errors.

  <p align="center">
    <img src="images/visual-builder-flow.png" alt="Lex Visual Builder Framework" width="750"/>
    <br>
    <em>Figure 2: Architecture of the TransferFunds intent mapped inside the Amazon Lex V2 Visual Builder.</em>
  </p>

## Tech Stack & Skills Learned
Conversational AI: Amazon Lex V2 (Intents, Custom Slots, Context Carryover, Visual Builder)
Serverless Compute: AWS Lambda
Infrastructure as Code (IaC):AWS CloudFormation
Security & Governance:AWS IAM (Resource-Based Policies)
Observability: Amazon CloudWatch (Log Analysis & Error Debugging)

## Lessons Learned & Troubleshooting
Strict Input Prerequisites: Discovered that input context tags behave as rigid prerequisite gates. Follow-up intents will not trigger in the test console unless the corresponding output intent executes first to initialize the context window.
IaaC Permission Gotchas: Encountered an operational hurdle where the CloudFormation stack successfully created resources but lacked the required resource-based permissions to invoke Lambda. Resolved this by manually adjusting the function’s IAM policy to allow principal access (`://amazonaws.com`) from the specific Lex alias ARN.

## Conversational Test Execution
Below is a demonstration of the functional dialogue flow tracking user inputs across active intents natively:

<p align="center">
  <img src="images/execution-success-chat.png" alt="Chatbot Validation Flow" width="450"/>
</p>
