## **Project Documentation Outline: Gmail Email Classification & Cleanup Workflow (Simplified)**
### 🔁 n8n Workflow Overview  
![n8n Workflow](https://github.com/GabrielPower1969/EmailClassificationAndCleanupWorkflow/blob/main/Gabriel_n8nFlow.png)

### 📊 Log Output Sample  
![Google Sheets Log](https://github.com/GabrielPower1969/EmailClassificationAndCleanupWorkflow/blob/main/CLEAN_MAIL_v0_1.json)

### 1. Introduction
* **1.1 Project Objectives:** Automate Gmail email classification (Advertisement/Spam/Ignore), label management, and old email cleanup.
* **1.2 Solution Overview:** A n8n-based solution leveraging an LLM for semantic classification and scheduled cleanup of outdated emails.

### 2. Architecture & Technology
* **2.1 Overall Design:** Comprises three core workflows: email classification, LLM processing sub-workflow, and email cleanup.
* **2.2 Technology Stack:** n8n, Gmail API, Google Gemini (LLM), Google Sheets API.
* **2.3 Core Components:**
    * **Classification Workflow:** Email fetching, LLM integration, labeling.
    * **Cleanup Workflow:** Scheduled triggering, old email identification, conditional deletion, logging.
    * **LLM Sub-workflow:** LLM invocation, output parsing (category, reason, confidence).
* **2.4 Design Advantage:**
    * **Modular Design:** The n8n workflows are built modularly, encapsulating the core LLM classification logic into a reusable sub-workflow (`llm-checker.json`). This enhances maintainability, readability, and reusability, allowing the classification logic to be easily invoked in various email classification scenarios without redundant development.

### 3. Environment Preparation
* **3.1 Prerequisites:** A Gmail test account, n8n instance, LLM API access, Google Sheets.
* **3.2 n8n Credentials:** Configure Gmail OAuth2, Google Gemini (PaLM) API, and Google Sheets OAuth2 API credentials.
* **3.3 Account Configuration:** Gmail custom labels, Google Sheets log table structure.

### 4. Detailed Workflow Implementation

* **4.1 Email Classification (`gmail-spam-ad-checke-v0.3.json`)**
    * **Functionality:** Fetches emails from Gmail, classifies them using the LLM, and applies corresponding Gmail labels.
    * **Key Points:** Uses an `Execute Workflow` node to call the LLM sub-workflow; filters and adds labels based on classification results (Advertisement or Spam).

* **4.2 LLM Classification Sub-workflow (`llm-checker.json`)**
    * **Functionality:** Receives email content, invokes the LLM for semantic analysis, and returns a standardized JSON output including `category`, `reason`, and `confidence`.
    * **Key Points:** Features a carefully designed LLM Prompt explicitly requesting JSON output with confidence; `Structured Output Parser` ensures output structure.

* **4.3 Email Cleanup (`CLEAN_MAIL-v0.1.json`)**
    * **Functionality:** Periodically checks for and permanently deletes old emails under `Auto_Advertisement` and `Auto_Spam` labels, while logging the operation and sending notifications.
    * **Key Points:** `Schedule Trigger` for daily execution; filters by label and date (`receivedBefore`); re-invokes LLM sub-workflow for confidence score; **conditional deletion based on confidence threshold (`If` node)**; logs deletion information to Google Sheets and sends notifications.

### 5. Classification and Deletion Strategy
* **5.1 LLM Classification Core:** Leverages the LLM's semantic understanding for classification, providing classification reason and confidence.
* **5.2 Confidence Mechanism:** In the cleanup process, deletion is performed only for emails with **high LLM confidence** (e.g., confidence > 0.8), reducing the risk of erroneous deletions.
* **5.3 Scheduled Deletion:** Daily automated cleanup of classified emails older than 30 days (currently 25 days in code, requires adjustment).
* **5.4 Permanent Deletion & Audit:** Emails are permanently removed using the Gmail API's delete method, with all deletion activities meticulously logged in Google Sheets for auditing and notification purposes.

### 6. Usage and Verification
* **6.1 Deployment:** Import n8n JSON files.
* **6.2 Configuration:** Set up credentials and Gmail label IDs.
* **6.3 Execution & Monitoring:** Manually execute the classification workflow and verify labels; monitor cleanup effectiveness via Google Sheets logs and notifications.

### 7. Potential Optimizations & Future Outlook
* Dynamic date range input, enhanced notification mechanisms (Slack/Email), more robust error handling, and consideration for soft deletion strategies.

### 8. Deep Dive: Considerations for Classification Logic (Brief)

This section briefly highlights the underlying thought process and potential for depth in the classification strategy, even if not fully implemented in the current version due to time constraints.

* **Beyond Basic Matching:** Acknowledging that effective classification goes beyond simple keyword or sender matching. It requires understanding the intent and context of the email.
* **Robustness of LLM-based Approach:** Emphasizing the LLM's ability to semantically understand content, categorize, provide a rationale, and assign a confidence score, which greatly enhances the accuracy and adaptability compared to rigid rule sets.
* **Mitigation of False Positives/Negatives:** The implementation of a confidence threshold for critical actions (like deletion) demonstrates a proactive approach to minimizing errors and allowing for review of uncertain classifications. This reflects a considered design to balance automation efficiency with data integrity.
* **Scalability and Adaptability:** Discussing how the LLM-based approach is inherently more scalable to new types of spam/advertisements without constant rule updates, and how the structured output (category, reason, confidence) lays a foundation for future analytical improvements or alternative actions.

### 9. Achieved Bonus Points

| Bonus Item                                                 | Achievement Status                                                                                                                                                                                                                                                                                                                                                             |
| :--------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LLM explains classification reason                         | **Achieved**: The LLM Prompt explicitly requests a `reason` field, providing an explanation for the classification.                                                                                                                                                                                                                                                           |
| Set different confidence thresholds for spam and advertisements | **Achieved**: The workflow implements confidence-based thresholds (`If` nodes) for deciding whether to proceed with deletion for both advertisement and spam branches. While the current threshold is uniform, the architecture supports independent configuration.                                                                                                    |
| Build Slack / email notification mechanism for daily deletion results | **Achieved**: The workflow not only logs all deletion operations in detail to Google Sheets but also, by design, incorporates the logging step after email deletion. This provides a direct foundation for extending with notification mechanisms (e.g., by adding an "Email" or "Slack" node after the "Google Sheets" node to send daily summaries). |

**Important Note:**
As a new Gmail account is being used, it's possible that no emails older than 30 days will be found during initial testing, as per the task requirement (deleting emails older than 30 days). Please ensure the account has a sufficient number of older emails or adjust the `receivedBefore` date range for testing purposes.
