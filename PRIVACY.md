# Privacy Policy for CrispTextAI

**Last Updated:** December 10, 2026

CrispTextAI ("the Extension") is a privacy-first Google Chrome extension designed to provide AI-powered writing assistance—including tone and style rewrites and inline grammar and spelling corrections—directly from the Chrome Side Panel and on webpages.

## 1. Overview & Architecture

CrispTextAI operates strictly on a **Bring-Your-Own-Endpoint / Bring-Your-Own-Credentials** model. 

* **No Developer Servers:** The developer of CrispTextAI does not operate any backend servers, analytics databases, or telemetry endpoints.
* **No Tracking or Ads:** The Extension contains no third-party tracking scripts, analytics SDKs, or advertising networks.

## 2. Information Stored Locally

To function, CrispTextAI saves your configuration locally on your device using Chrome's built-in storage API (`chrome.storage.local`):

* **Endpoint Configuration:** Your custom OpenAI-compatible Base URL or Chat Completions URL.
* **Model ID:** The model identifier you specify for your endpoint.
* **API Key:** Your optional API key or authentication token. *(Note: As disclosed in the extension settings, data in `chrome.storage.local` is stored locally on your machine by Chrome and is not separately encrypted by the extension.)*
* **UI Preferences:** Your local toggle settings (such as showing the selection icon or enabling quick actions in input fields).

This configuration data remains on your local device and is never transmitted to the Extension's developer.

## 3. How User Text & Data Are Processed

CrispTextAI processes webpage content and user-entered text **only when you explicitly initiate an action** (such as clicking **Process**, **Run**, or selecting a quick action):

* **Website Content & User Input:** When triggered, the Extension reads the text you typed into the Side Panel, highlighted on a webpage, or focused inside an editable input field (excluding password fields).
* **Transmission to Your Configured Endpoint:** That text—along with your configured API key in the request header—is sent directly from your browser over HTTP/HTTPS to the **exact API endpoint URL you configured**.
* **Third-Party Endpoint Policies:** Because you choose the AI provider or self-hosted endpoint (e.g., OpenAI, a local LLM server, or another compatible provider), any text sent to that endpoint is governed by the privacy policy and terms of service of the endpoint provider you selected.

## 4. Browser Permissions Used

CrispTextAI requests only the permissions required for its single purpose of writing assistance:

* **`sidePanel`:** Displays the CrispTextAI workspace for reviewing rewrite variants and inline grammar diffs.
* **`storage`:** Saves your API endpoint URL, model ID, optional API key, and preferences locally via `chrome.storage.local`.
* **`activeTab` / `scripting`:** Displays the floating selection trigger and suggestion overlay on webpages upon interaction, and replaces text on the page only when you click **Replace**.
* **`contextMenus`:** Adds a right-click menu option to send highlighted text to CrispTextAI.
* **`clipboardWrite`:** Copies rewritten or corrected text to your system clipboard exclusively when you click a **Copy** button.
* **`offscreen`:** Handles browser API or clipboard operations required by Manifest V3 service workers during user-initiated actions.
* **`Host Permissions (`http://*/*`, `https://*/*`)`:** Enables text selection and replacement on webpages you visit and allows direct network requests from your browser to your configured OpenAI-compatible API endpoint.

## 5. Data Sharing, Sale, and Retention

* **No Data Sale or Transfer:** CrispTextAI does not sell, rent, trade, or transfer user data to third parties, data brokers, or advertisers.
* **Retention:** CrispTextAI does not retain logs or copies of your processed text. Text exists only transiently in memory during your active session and is cleared when you click **Clear**, **Discard**, or close the panel. Locally stored settings persist until you modify them or uninstall the Extension.

## 6. Children's Privacy

CrispTextAI is not directed at children under the age of 13, and we do not knowingly collect personal information from children.

## 7. Changes to This Privacy Policy

If CrispTextAI's data practices change in future updates, this Privacy Policy will be updated with a revised "Last Updated" date in this repository.

## 8. Contact

If you have questions about this Privacy Policy or how CrispTextAI handles data, please open an issue in this GitHub repository or contact the developer via the support link listed on the Chrome Web Store listing.
