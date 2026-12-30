# Haruna Privacy Policy

**Last updated December 30, 2026**

**Operator** — [OPERATOR NAME]  
**Privacy requests, corrections, deletion and security reports** — <haruna.app@hotmail.com>

This policy covers the Haruna Discord bot, dashboard, API, background services and Haruna Play. It also applies if you belong to a server that uses Haruna and have never signed in to our dashboard or run a command.

Haruna receives data from Discord, from you, from server administrators and from other members, for example when someone submits a report. The features enabled in your server, channel permissions and your interactions determine which data we process. The [Terms of Service](./terms.md) explain how these features work and how to report misuse.

## 1. Who makes decisions about your data

The operator named above decides how to run and secure Haruna, manage sessions and plans, and respond to rights requests. Server administrators choose which features to enable, how rules apply, who can see logs and what to do with exported files. They may have independent obligations for those decisions. When we process data on their instructions, we assist them with requests about that processing.

Discord operates its own platform under the [Discord Privacy Policy](https://discord.com/privacy). If you are unsure who holds a record, contact us. You can submit a request directly to us even if you have left the server or lost access to Discord.

## 2. What we process and why

| Feature | Information processed and purpose |
| --- | --- |
| Discord identity and server access | User and server IDs, usernames, display names, avatars, server names and icons, account and join dates, roles, permissions, channel details, emojis and membership status. We use these to verify access, address messages, render cards and apply server settings. |
| Dashboard and plans | Discord OAuth authorization codes, access and refresh tokens, session identifiers, server memberships, plan tier, assigned server and configuration changes. We use them to sign you in, check administrative authority, refresh sessions and enforce quotas. The dashboard requests Discord’s `identify` and `guilds` scopes. Haruna Play also uses identity authorization. |
| Messages and protection | Discord can deliver content from accessible server channels, including messages from people who have never invoked Haruna. Enabled features may inspect text, links, mentions, attachment names, reactions, edits, deletions, message IDs and timestamps to detect spam or forbidden content, run cleanup commands, enforce rules and award activity. |
| Reports and moderation | Reporter, subject and staff IDs, questions, answers, categories, evidence links, case reasons, warnings, sanctions, status, incident times and rule matches. We use these to route, investigate and resolve reports, detect repeat violations and document actions. |
| Roles, membership and events | Member lists, nicknames, prior and applied names, role assignments, expiration dates, reaction choices, scheduled event details and batch progress. We use them to maintain tags, restore or remove roles, schedule actions and announce changes. |
| Levels and virtual economy | Activity indicators, message and interaction IDs, names, XP, ranks, badges, reward cooldowns, balances, senders, recipients, amounts and transaction times. We use these to calculate rewards, reconcile transfers, prevent duplicate awards and display rankings. Some balances are global and others belong to a particular server. |
| Giveaways | Host and entrant IDs, eligibility roles, entries, prize details, times, winners and notification status. We use these to validate entries, draw winners and announce results. |
| Customization | Uploaded images, backgrounds, templates, links, colors, server profiles, language and module settings. We store or transform them to display your configuration, previews, announcements and cards. |
| Operations and support | Connection information such as IP addresses, request times, event or job identifiers, failure codes, diagnostics, support correspondence and material you send us. We use them to deliver requests, limit abuse, investigate incidents and respond to you. |

Haruna does not need your Discord password. Sign in through Discord’s own authorization page. Avoid sending secrets, financial records or other sensitive information through the service.

## 3. Tickets, transcripts and staff access

Ticket channels can contain private conversations. Participants, staff with channel access and administrators may see them. When a ticket is closed with an export, Haruna reads the available message history and creates a JSON transcript. It can include message text, author names and IDs, timestamps, embeds, attachment names and links, the server and channel IDs, ticket category, participants, staff IDs and the closing reason.

Haruna sends the export to the server’s configured Discord log channel. The current export workflow builds the file in memory. It does not maintain a separate archive of those transcript files in Haruna’s database. Ticket management records are separate. Deleting the ticket channel does not delete the exported file, the log message or copies downloaded by staff.

The transcript viewer reads a JSON file you select in your browser. Opening it in the viewer does not upload the file to Haruna. Following a link in the transcript can send a request to Discord or another site.

## 4. Haruna Play and voice channels

Haruna processes voice channel membership, user and server IDs, playback permissions, track requests, searches and links, queue actions, playlist names, saved track references and playback state. A server may log voice channel joins, moves and departures. Haruna uses voice connections to play audio. Its current voice features do not record or transcribe members’ conversations.

Haruna sends music searches and track references through Lavalink and its configured search or playback providers. The providers involved depend on the source and deployment. For text-to-speech, the DuncteBot integration sends the requested text and language to Google’s speech service. The generated speech is audible in the voice channel. Do not submit confidential text. Shared playlists and queue information may be visible to other participants.

## 5. Automated actions and visibility

Configured rules can evaluate message patterns, links, names, account age, join rates, prior warnings and other activity. Depending on the server’s settings, Haruna may flag a report as urgent, delete messages, assign a quarantine role, issue warnings, restrict access, time out, kick or ban a member. Posting in a designated trap channel can itself trigger enforcement. Automated actions can be incorrect.

You may ask the server’s moderators for human review. You may also email us to request review of Haruna’s processing, an explanation of the relevant criteria and correction of inaccurate data. Include the server ID, approximate time and case ID if known. We will address requests within our control and help route server-specific issues.

Server settings determine where cards, leaderboards, event notices, winners, logs and moderation information appear. Some are public to a channel. Other results go to direct messages or staff channels. Reports are not guaranteed to be anonymous. Authorized staff may see who submitted a report. Administrators should restrict access to logs and evidence.

## 6. Cookies, local storage and security

- **Sign-in** — Temporary OAuth state and return cookies last up to 10 minutes. A dashboard session can last up to 30 days from creation. Signing out invalidates that session. Haruna stores a hash of the session identifier and encrypts the Discord tokens held in the dashboard session store.
- **Preferences** — A language cookie lasts up to one year. Your browser may keep recent colors and viewer preferences in local storage until cleared. Short-lived interface caches may also use session storage.
- **Playback** — Haruna Play uses short-lived authorization and session credentials to connect controls to a voice session. A connected control session can last up to one hour before renewed authorization is needed.

Clearing browser storage can sign you out or reset preferences. You can also revoke Haruna in Discord’s Authorized Apps settings. Revocation does not remove existing server records.

We use permission checks, server-specific access controls and rate limits. No system is completely secure. If you suspect unauthorized access, contact us promptly. We will investigate and notify affected people, Discord and competent authorities as required.

## 7. Sharing and international processing

We share data as needed with Discord to perform actions and deliver content, with intended recipients and server staff as described above, and with providers that run hosting, storage, networking, media delivery, search and audio services. Loading an image or emoji from an external content delivery network can disclose your IP address and request information to that network. If you purchase a plan, the seller or payment provider handles checkout under its own privacy notice. Haruna uses the resulting entitlement to provide access.

We may disclose information when legally required or as lawfully necessary to respond to a security incident, protect people or establish or defend legal claims. We do not sell Discord data, use it for targeted advertising or use Discord message content to train AI models.

Discord and service providers may process data outside your country. Where required, we use a permitted transfer mechanism, such as an applicable adequacy decision or approved contractual safeguards. Contact us for information about the providers and safeguards relevant to your data.

## 8. Retention and deletion

Different records have different lifetimes. Haruna uses persistent database storage, temporary caches and background queues. Expiration of a feature, such as a timeout, does not necessarily erase the record of the action.

| Record | Retention in the current service |
| --- | --- |
| Dashboard sessions | Valid for up to 30 days. Sessions can end earlier on logout or failed authorization. Expired records are removed during session cleanup. |
| Security rule hits | The cleanup routine removes hits older than 365 days. This window does not apply to submitted reports, warnings or Discord logs. |
| Moderation case history | The rolling case list keeps up to 100 recent cases per server as cases are added. Separate warnings, reports and staff logs follow their own lifetimes. |
| Temporary roles and pending work | Active grants are tracked until removal or cancellation is processed. A paused module or a failed operation can delay cleanup. Queued work and caches are retained for processing, retries and recovery. |
| Music library | Saved playlists remain until deleted or no longer needed. Cached track records unreferenced by playlists are eligible for cleanup after seven days without an update. |
| Other persistent records | Settings, uploaded assets, membership and role state, XP, balances, transaction history, giveaway records, tickets, reports and plan assignments may persist across restarts and periods of inactivity. There is no single automatic deletion period for these records. We keep them as needed for the feature, dispute handling, security or a legal requirement. |

Leaving a server, disabling a feature or removing Haruna does not automatically erase all records. We will promptly delete Discord API data when it is no longer needed, when required by Discord, when we stop operating the relevant service or upon a valid deletion request, except to the extent retention is required by law. Copies in backups, where used, may remain until overwritten in the backup cycle. Discord messages, files and copies retained by server staff are subject to their own controls. We can help identify where those copies were sent.

## 9. Legal grounds and rights

Where a legal basis is required, we rely on the basis appropriate to each purpose. This may include providing a service you request under our agreement, legitimate interests in secure operation and abuse prevention after considering your rights, compliance with legal obligations, and consent where required. You can withdraw consent for future processing. Optional features may stop working if required information is unavailable.

Depending on applicable law, including Brazil’s LGPD, you may request confirmation of processing, access, correction, portability, information about sharing, restriction, objection, anonymization, blocking or deletion. You may ask about the consequences of declining consent, request review of automated decisions and complain to a competent authority, including Brazil’s [ANPD](https://www.gov.br/anpd/pt-br).

**To exercise your rights, email <haruna.app@hotmail.com>.** State the action you want, your Discord user ID if available and the relevant server, feature or approximate date. For example, you can write “Please delete my Haruna records for this server” and include the server ID. You do not need to contact a server administrator first. Do not send passwords, session tokens or unnecessary identity documents.

We may ask for proportionate proof of account ownership or authority to act for someone else. We will respond within applicable legal deadlines, protect other people’s information and explain any limitation on our response. A request concerning your own data does not authorize deletion of another person’s records.

## 10. Younger users and changes

Haruna is intended for people who meet Discord’s minimum age requirements and are at least 13. If you believe we have received data about someone below the applicable minimum age, contact us so we can investigate and remove it as required. Where children’s or teenagers’ data is involved, we consider their best interests and apply the protections required by law.

We will revise the date at the top when we update this policy. We will notify users of material changes through appropriate service channels and seek consent when required. For questions, email **<haruna.app@hotmail.com>**.
