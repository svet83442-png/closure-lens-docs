# Closure Lens privacy notice

Closure Lens is provided by AI for Project Management. For privacy questions or requests, contact [support@aiprojectsmgmt.com](mailto:support@aiprojectsmgmt.com).

## Information processed

When a user starts a review, Closure Lens reads the Jira issues, plans, comments, links and text fields within the selected scope, and any selected Confluence pages, pasted commitments or extracted document text. Jira and Confluence requests use the invoking user's permissions. Uploaded files are parsed in the browser. The extracted text is sent to Forge for the review. Original files are not stored by the app.

## AI and storage

The app sends bounded source excerpts to Atlassian Rovo for analysis. Rovo processing and AI credit usage follow the customer's Atlassian configuration. The app has no separate external model endpoint.

Forge key-value storage holds the review scope, source bundle and analysis under random tokens bound to a hash of the requesting account ID. Review sessions expire after one hour. Forge may take up to 48 hours to delete expired storage entries. Short-lived markers help prevent duplicate Jira publication. The app also stores account IDs associated with the requesting user and identifiable source mentions or comment authors for privacy reporting. It uses Atlassian’s Personal Data Reporting API to identify accounts requiring data removal or refresh and removes affected review sessions.

## Jira writes and access

A user must confirm before a follow-up or summary is created in Jira. New issues inherit the destination project's visibility and may be visible to more people than the source material. Administrators should review project permissions and default issue security.

For questions about access, correction or deletion, contact the support address above. Your Atlassian administrator can also manage app installation and access under your organization's policies.
