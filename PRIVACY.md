Privacy Policy for CrispTextAI
==============================

**Last Updated:** December 20, 2026

CrispTextAI (“the Extension”) is a privacy-first Google Chrome extension designed to provide AI-powered writing assistance—including tone and style rewrites and inline grammar and spelling corrections—directly from the Chrome Side Panel and on webpages. The Extension supports two processing engines, and the user chooses which one to use: a **local WebGPU engine** that runs small language models entirely on-device, or a **user-configured OpenAI-compatible API endpoint**.

#1. Overview & Architecture
---------------------------

CrispTextAI operates on a **user-chosen engine** model:

*   **Local engine (private by default):** Small language models (e.g., SmolLM2, Qwen3, Llama 3.2, Gemma, Phi, Mistral) are downloaded once from public Hugging Face repositories (mlc-ai) and cached on the user's device. All text processing happens locally via WebGPU—**no text ever leaves the device**.
*   **API engine (Bring-Your-Own-Endpoint / Bring-Your-Own-Credentials):** When selected, text and the user's API key are sent directly from the browser to the exact API endpoint URL the user configures.
*   **No Developer Servers:** The developer of CrispTextAI does not operate any backend servers, analytics databases, or telemetry endpoints.
*   **No Tracking or Ads:** The Extension contains no third-party tracking scripts, analytics SDKs, or advertising networks.

#2. Information Stored Locally
------------------------------

To function, CrispTextAI saves configuration locally on the user's device using Chrome’s built-in storage API (`chrome.storage.local`):

*   **Endpoint Configuration (API engine):** The custom OpenAI-compatible Base URL or Chat Completions URL.
*   **Model ID (API engine):** The model identifier specified for the endpoint.
*   **API Key (API engine):** The optional API key or authentication token. _(Note: As disclosed in the extension settings, data in `chrome.storage.local` is stored locally on the machine by Chrome and is not separately encrypted by the extension.)_
*   **Engine Preferences:** The selected engine (local or API), the chosen local WebGPU model, and the auto-load-on-browser-startup setting.
*   **Downloaded-Models Registry:** Model IDs, sizes, and download dates for local models, used to display and delete cached models in Settings.
*   **UI Preferences:** Local toggle settings (such as showing the selection icon or enabling quick actions in input fields).

When the local engine is used, the browser’s **Cache Storage** (under the extension’s origin) also holds the downloaded model weights, tokenizer files, and WebAssembly libraries—ranging from a few hundred megabytes to several gigabytes per model. All of this data remains on the local device, is never transmitted to the Extension’s developer, and can be removed at any time via the “Downloaded on this device” list in Settings or by uninstalling the Extension.

#3. How User Text & Data Are Processed
--------------------------------------

CrispTextAI processes webpage content and user-entered text **only when the user explicitly initiates an action** (such as clicking **Process**, **Run**, or selecting a quick action):

*   **Local Engine Mode:** Text is processed entirely on the device by the locally cached model via WebGPU. No text is uploaded anywhere. The only network requests made in this mode are downloads of public model files (weights, tokenizer, WebAssembly) from Hugging Face when the user chooses to download a model; these requests contain no user text or personal data.
*   **Website Content & User Input (API engine mode):** When triggered, the Extension reads the text typed into the Side Panel, highlighted on a webpage, or focused inside an editable input field (excluding password fields).
*   **Transmission to the Configured Endpoint (API engine mode):** That text—along with the configured API key in the request header—is sent directly from the browser over HTTP/HTTPS to the **exact API endpoint URL configured by the user**.
*   **Third-Party Endpoint Policies:** Because the user chooses the AI provider or self-hosted endpoint (e.g., OpenAI, a local LLM server, or another compatible provider), any text sent to that endpoint is governed by the privacy policy and terms of service of the endpoint provider selected.

#4. Browser Permissions Used
----------------------------

CrispTextAI requests only the permissions required for its single purpose of writing assistance:

*   **`sidePanel`:** Displays the CrispTextAI workspace for reviewing rewrite variants and inline grammar diffs.
*   **`storage`:** Saves the API endpoint URL, model ID, optional API key, engine selection, local-model choices, downloaded-models registry, and UI preferences locally via `chrome.storage.local`.
*   **`activeTab`:** Displays the floating selection trigger and suggestion overlay on webpages upon interaction, and replaces text on the page only when the user clicks **Replace**.
*   **`contextMenus`:** Adds a right-click menu option to send highlighted text to CrispTextAI.
*   **`clipboardWrite`:** Copies rewritten or corrected text to the system clipboard exclusively when the user clicks a **Copy** button.
*   **`offscreen`:** Hosts the local WebGPU inference engine (model download and text processing) and supports browser API operations required by Manifest V3 service workers during user-initiated actions.
*   **Host Permissions (`http://*/*`, `https://*/*`):** Enables text selection and replacement on webpages visited, allows direct network requests from the browser to the user-configured OpenAI-compatible API endpoint, and allows downloading public model files from Hugging Face when the local engine is used.

#5. Data Sharing, Sale, and Retention
-------------------------------------

*   **No Data Sale or Transfer:** CrispTextAI does not sell, rent, trade, or transfer user data to third parties, data brokers, or advertisers.
*   **Retention:** CrispTextAI does not retain logs or copies of processed text. In API engine mode, text exists only transiently in memory during the active session and is cleared when the user clicks **Clear**, **Discard**, or closes the panel. Locally stored settings persist until modified or until the Extension is uninstalled. Downloaded local-model weights persist in Cache Storage until the user deletes them in Settings or uninstalls the Extension.

#6. Children’s Privacy
----------------------

CrispTextAI is not directed at children under the age of 13, and we do not knowingly collect personal information from children.

#7. Changes to This Privacy Policy
----------------------------------

If CrispTextAI’s data practices change in future updates, this Privacy Policy will be updated with a revised “Last Updated” date in this repository.

#8. Contact
-----------

If you have questions about this Privacy Policy or how CrispTextAI handles data, please open an issue in this GitHub repository or contact the developer via the support link listed on the Chrome Web Store listing.
