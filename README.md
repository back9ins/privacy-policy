# Privacy Notice

BackNine Insurance and Financial Services, Inc. ("BackNine," "we," "us") provides this notice for information collected through https://back9ins.com and two BackNine plugins for ChatGPT. The BackNine BOSS plugin uses an authorized BOSS connection. BackNine Quote & Apply in ChatGPT provides public estimates and can start or update an application without a BOSS login. Each plugin’s data practices are described below.

## Website information

- What personally identifiable information is collected from you through the website, how it is used and with whom it may be shared.
- What choices are available to you regarding the use of your data.
- The security procedures in place to protect the misuse of your information.
- How you can correct any inaccuracies in the information.

### Information Collection, Use, and Sharing

We are the sole owners of the information collected on this site. We only have access to/collect information that you voluntarily give us via email or other direct contact from you. We will not sell or rent this information to anyone.

We will use your information to respond to you, regarding the reason you contacted us. We will not share your information with any third party outside of our organization, other than as necessary to fulfill your request.

Unless you ask us not to, we may contact you via email in the future to tell you about specials, new products or services, or changes to this privacy policy.

### Your Access to and Control Over Information

You may opt out of any future contacts from us at any time. You can do the following at any time by contacting us via the email address or phone number given on our website:

See what data we have about you, if any.

Change/correct any data we have about you.
Have us delete any data we have about you.
Express any concern you have about our use of your data.

### Security

We take precautions to protect your information. When you submit sensitive information via the website, your information is protected both online and offline.

Wherever we collect sensitive information, that information is encrypted and transmitted to us in a secure way. You can verify this by looking for a lock icon in the address bar and looking for "https" at the beginning of the address of the Web page.

While we use encryption to protect sensitive information transmitted online, we also protect your information offline. Only employees who need the information to perform a specific job (for example, billing or customer service) are granted access to personally identifiable information. The computers/servers in which we store personally identifiable information are kept in a secure environment.

If you feel that we are not abiding by this privacy policy, you should contact us immediately via telephone at (800) 790-1951 or via email at privacy@back9ins.com.


## BackNine BOSS plugin for ChatGPT

### Connecting your account

Using the plugin requires a BackNine account with ChatGPT access enabled and your authorization through BackNine's sign-in and consent flow. Sign in directly to BackNine; do not enter your BOSS password, authentication codes, API keys, or other secrets into a chat message.

Authorization is tied to the BackNine user and agent or agency login that approved the connection. Changing your active BOSS login does not transfer an existing connection to a different agent or agency. The connection uses an OAuth access token to authenticate requests on your behalf.

### Information processed and purposes

Depending on your request and account permissions, we process:

- **Account and connection information:** BackNine user, login, agent or agency identifiers; authorization scope; connection creation, expiration, revocation, and last-used timestamps; and a hashed access-token value. We use these to authenticate requests, enforce permissions, manage connections, and prevent unauthorized access.
- **Task-specific requests:** Tool names, search terms, filters, record identifiers, and other arguments sent by ChatGPT to fulfill your request. A navigation search, for example, sends the task you want help completing. The plugin does not require your full conversation history.
- **BOSS results:** Authorized case and electronic-application information, including available party names and contact details, status, carrier and product information; carrier appointments; commission payments and pay periods; and supported document information. We retrieve and return the information needed for the requested task.
- **Catalog and guidance information:** Carrier and product catalogs, supported product-guide content, and customer-facing BOSS or Quote & Apply navigation guidance.
- **Illustration information:** If you request an illustration for an authorized cached quote, the service sends the quote information needed by the carrier to generate an illustration and stores the resulting document.
- **Operational and security records:** Request timestamps, network IP addresses, user-agent information, request identifiers, routes, response status, account and connection identifiers, tool usage, and diagnostic errors. These support service operation, troubleshooting, access auditing, and abuse prevention.

Only request information you are authorized to use and disclose. Do not submit Social Security numbers, government identifiers, payment-card or banking credentials, medical records or protected health information, or authentication secrets through the plugin. The service applies filtering to known sensitive fields and patterns before returning tool results. Filtering is not a guarantee that arbitrary free-text notes or documents contain no sensitive information; sensitive records should be viewed directly in BOSS.

The connection retrieves information and provides navigation guidance. The illustration-generation tool additionally sends quote information to a carrier and stores the resulting illustration. The plugin does not create or modify electronic applications or send text messages.

### Recipients and sharing

When you use the plugin, BackNine sends the requested tool results to OpenAI so ChatGPT can respond to you. These results can include personal information from the authorized BOSS records described above. OpenAI's handling of information in ChatGPT is governed by its applicable privacy policy, terms, account settings, and any agreement with your organization. See [OpenAI's privacy policy](https://openai.com/policies/privacy-policy/).

When you request illustration generation, the relevant insurance carrier and its illustration service receive the quote information needed to generate it. BackNine's infrastructure and service providers process information needed to host, secure, and operate the service. Authorized BackNine personnel can access information needed for support, operations, and security. We may also disclose information when required by law or to address fraud or security incidents.

We do not sell or rent information collected through this connection.

### Retention

Authorization validity and data deletion are different:

- **Authorization codes:** A code can be used once and expires after five minutes if unused.
- **Access tokens:** A newly issued token is valid for up to 30 days unless revoked sooner. BackNine stores a hash of the token, together with connection metadata. Expiration or revocation prevents further authorized use; it does not itself delete the stored connection record.
- **Illustration download links:** Links returned by the plugin expire after ten minutes. Link expiration does not delete the underlying illustration document.
- **Connection records, tool-usage records, application/security logs, and backups:** BackNine retains this information for six years. Token expiration or revocation does not shorten this retention period.
- **BOSS records and generated documents:** BackNine retains BOSS records and generated documents, including illustrations, for six years. Connecting or disconnecting the plugin does not change this retention period.

Information already returned to ChatGPT is subject to OpenAI's retention rules and your ChatGPT controls. Disconnecting BackNine does not erase previous ChatGPT conversations or their contents.

### Your choices and requests

You can decline authorization. You can stop future access by using the ChatGPT connection-removal control in BOSS. This revokes the user's BackNine ChatGPT grants; reconnecting requires authorization again. You can also remove the plugin or its connection in ChatGPT. Removing a connection does not delete underlying BOSS records, connection history, or previous chat messages.

Contact privacy@back9ins.com or (800) 790-1951 to request access, correction, deletion, or information about retention, or to raise a privacy concern. We may need to verify your identity and your authority over the affected records. Some BOSS records concern clients or other parties and may be subject to legal, contractual, or carrier retention requirements. We will explain any applicable limitation when responding to your request.

For information already held in ChatGPT, use ChatGPT's account and data controls or contact OpenAI. BackNine cannot remove information from another provider's systems by revoking an OAuth token.

### Security

The connection uses HTTPS, OAuth authorization with PKCE, scoped account permissions, token hashing, and access checks. Sensitive authentication parameters are filtered from application parameter logs. These safeguards reduce risk but do not guarantee that all free-text content is safe to disclose. Keep credentials out of prompts and use BOSS directly for sensitive information.

## BackNine Quote & Apply in ChatGPT

BackNine Insurance and Financial Services, Inc. operates BackNine Quote & Apply in ChatGPT. This U.S. plugin provides illustrative life insurance estimates from participating insurers and can start or update an application at your direction. You can use the plugin without signing into BackNine.

**Information we receive and why.** When you request an estimate, ChatGPT sends the scenario inputs needed for the product you selected. These can include your state, birthdate, rating gender, coverage amount, term, payment frequency, and applicable financial choices. BackNine uses the information to obtain illustrative prices. The estimates use a fixed example profile. Keep health information, smoking or substance history, medical records, government identifiers, payment details, and passwords out of chat. Enter actual health information on Quote & Apply if you choose to continue.

If you select an estimate and expressly confirm that you want to start an application, BackNine saves an application record and its selected example and sends a private link back to ChatGPT for you to open. If you confirm a supported change, BackNine processes the name, email address, phone number, birthdate, or rating gender you ask to update, as applicable. ChatGPT and BackNine also exchange limited-use identifiers to select an estimate or resume an application. Treat your continuation link as private. Completing an application and signing take place on Quote & Apply.

**Who receives information.** Participating insurers and their quotation services may receive the scenario information they need to calculate illustrative prices. BackNine’s service providers process information to operate and secure the service, and authorized BackNine personnel may access information for operations, support, or security. OpenAI receives the tool results needed to respond in ChatGPT, including returned estimates or the private application link when applicable. OpenAI’s handling of those results and your conversation is governed by its own privacy policy and your ChatGPT account settings. The insurer receives application information through the Quote & Apply and carrier process when you choose to complete and submit your application. [OpenAI privacy policy](https://openai.com/policies/privacy-policy/)

**How long information is kept.** If you request an estimate, BackNine caches quote responses and associated scenario information for up to 24 hours. You can select an estimate in ChatGPT for 30 minutes. In-chat application access tokens also expire after 30 minutes and can be renewed. If you start an application, BackNine saves the application, including any confirmed edits and quote history, as an application record. These records, including incomplete applications, have no fixed automatic deletion date. You can request deletion, subject to any applicable retention obligations.

Our production application and security logs record operational details such as request time, IP address, request path, and status. Fairway filters public v2 request fields from its application and audit logs. The production application and security log groups are configured for 2,192 days (approximately six years). Separate load balancer access logs have no configured automatic expiration. Automated production application database backups are configured for seven days, and automated quote-cache snapshots for one day. An expired link or token does not delete stored records, backups, or copies held by OpenAI.

**Your choices.** You can stop before creating an application, remove the plugin, and manage your conversation through ChatGPT’s data controls. To request access, correction, or deletion of information held by BackNine, email privacy@back9ins.com or call (800) 790-1951. We may need to verify your identity and your authority over the record. Retention obligations can limit deletion. Use OpenAI’s controls or contact OpenAI about information it holds.

## Contact and changes

For questions about this notice or the BackNine plugin, contact privacy@back9ins.com or (800) 790-1951. Updates to this notice will be published at this URL.

Last updated: December 13, 2026.
