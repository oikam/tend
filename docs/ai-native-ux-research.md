# How AI-native products structure their UI (research, 2 Dec 2026)

Scope note: every product claim below comes from a page opened on 2 Dec 2026, cited as [S#]. Almost all are official docs; third-party sources are marked. "Not verified" means I did not open a page that confirms it. Not researched for lack of time: Cursor, Sierra, Decagon, Notion AI, Superhuman, Shortwave.

## 1. Product by product

### ChatGPT (official docs)
1. **Home:** one composer with a Chat / Work switcher; "Scheduled" sits in the sidebar [S1][S2]. The standalone "ChatGPT agent" is discontinued and replaced by Work [S3].
2. **Intent:** plain language ("You don't need a perfect first prompt or special commands"), `@` to name a plugin, attached files, voice [S1][S4].
3. **Progress:** the doc examples show a single collapsed line, "Worked for 2m 30s ›", then a short plain summary. "ChatGPT shows its progress and pauses when it needs information or approval" [S1].
4. **Results:** a file card in the chat that opens a preview next to it; you ask for changes without starting over [S1][S4]. Canvas and direct editing: not verified.
5. **Approval:** a permissions control below the composer with three plain choices: Ask for approval, Approve for me (automatic review, only asks when something looks unsafe), Full access [S5]. In scheduled tasks, an action that sends a message or changes external data may need approval and the task pauses until you review [S2].
6. **Background:** create a task by asking in chat ("Let me know when my package is delivered"); ChatGPT confirms it in the conversation. All tasks live on one Scheduled page (review results, pause, edit, delete). Push or email notification. Tasks can also fire on events such as a new email, set up as Trigger / Condition / Prompt [S2].
7. **Rules:** projects hold chats, files and instructions; skills reuse a workflow [S1]. Custom-instructions and memory screens: not verified.
8. **Hidden:** in Work the app "hides technical details like Git or shell commands" and "prefers nontechnical language and finished outputs"; the technical view exists only in Codex [S1].

### Claude (official help center)
1. **Home:** one message box. The new experience removes the Chat / Cowork choice: "you don't need to decide which option better suits your task" [S6]. Quick questions and long tasks share one "Recents" list [S6].
2. **Intent:** describe the outcome "the way you'd brief a colleague"; "+" menu for connectors; Claude may ask multiple-choice questions [S6][S7].
3. **Progress:** Claude makes a plan, shows progress indicators per step, surfaces its reasoning, and you can steer mid-task or from your phone [S8].
4. **Results:** an artifact "opens beside your conversation"; edit by talking or directly in it; highlight text and click "Edit with Claude" to change just that part [S9].
5. **Approval:** a permission setting in the message box: Auto (keeps working, an automated safety check runs before most actions), Manual (asks each time, Allow or Deny), Skip. A single tool, such as one that sends email, can be set to "Always ask" in every mode. Permanent file deletion always needs an explicit "Allow". The docs advise staying close for "money, messages sent as you, important files" [S8][S6].
6. **Background:** describe a recurring task in chat; Claude replies with name, schedule and what it does, and you click "Schedule". One Scheduled tasks page; each task carries its own approval mode [S7]. Work continues in the cloud and the result waits in the conversation [S6].
7. **Rules:** "Instructions for Claude" in settings, project instructions and memory, and skills ("teach Claude how you like a task done") [S6].
8. **Hidden:** no mode to pick, no web-search toggle ("Claude searches the web when it helps") [S6]. Claude Code permission modes: not verified separately.

### Grok (official, thin material)
1. **Home:** a home composer, with a sidebar for chats, Projects and Bots [S11]. Exact layout: not verified. Grok inside X: not verified.
2. **Intent:** automation instructions "read like any chat message"; `@` mentions a connector; suggested templates [S10].
3. **Progress:** a "thinking section" with thinking steps [S11].
4. **Results:** not verified.
5. **Approval:** approval requests offer "Always allow, Allow once, or Deny" (Grok Bot) [S11].
6. **Background:** Automations run on a schedule or an email trigger. "Every run is a full conversation" saved in a run history you can open and continue. You choose email, app notification, both or neither. "Run now" tests one. Can be created from chat [S10].
7. **Rules:** custom instructions exist in settings [S11]; details not verified.
8. **Hidden:** not verified.

### Lovable (official docs)
1. **Home (in a project):** chat panel on the left of the editor, next to the app preview [S12].
2. **Intent:** plain text ("describe the outcome you want rather than the implementation"), microphone dictation, a mode picker (Build / Chat / Plan), `@` for context, `/` for skills, attach files or a screenshot [S12].
3. **Progress:** activity cards for each action; clicking one opens a Details view where the preview normally sits. Questions arrive as a card above the input, one question per card, with options and a labelled "Lovable's pick"; Lovable keeps building what does not depend on the answer [S12].
4. **Results:** the live app itself. In Plan mode the plan opens in a Plan view you can edit directly, or select part of it and comment; then Approve or Skip [S13]. Visual edits: not verified.
5. **Approval:** Lovable always waits when "a step would be hard to undo, such as deleting data, spending money, or contacting people" [S12]. Each response has "Undo latest edit", "Revert to this version", and a "Preview" of the app as it was then; plans keep version history [S12][S13].
6. **Background:** follow-ups can be sent while it works; time and cost shown per message [S12].
7. **Rules:** an "Instructions" item in the chat menu for persistent instructions; skills [S12].
8. **Hidden:** settings, history and integrations sit behind one "+" menu, not in permanent navigation [S12].

### Intercom Fin (official help center)
1. **Home:** the team inbox. Fin gets its own folder with views such as "Escalated & Handoff" and "Needs teammate input" [S14][S15].
2. **Intent (owner):** Guidance and Procedures written "in natural language, just like you would when training a teammate"; AI can draft a procedure from an outline [S16][S17].
3. **Work shown:** the teammate sees Fin's draft reply, its confidence, and "Show reasoning" [S15].
4. **Results:** the draft sits in the conversation; the teammate picks "Approve original solution", "Give Fin an answer" (Fin redrafts, then Approve or "Ask Fin to iterate"), or "Take over from Fin" [S15].
5. **Approval:** Human in the Loop (beta) is "one decision instead of the whole conversation": Fin asks for exactly the missing fact or sign-off, for example on refunds. A timeout rule decides what happens if nobody answers. The customer sees "Let me check with the team" [S15]. Simulations test a procedure before it goes live [S17].
6. **Background:** reports on escalation rate and reason [S16].
7. **Rules:** two kinds, kept distinct: Escalation Rules (deterministic, on data) and Guidance (plain language, max 2,500 characters each, 100 live). A writing assistant flags ambiguity, redundancy and contradictions between rules [S16][S14].
8. **Hidden:** you do not write Fin's questions to teammates; it works them out [S15].

### Shopify Sidekick (official help center)
1. **Home:** the Sidekick field is part of Shopify Home, with up to 5 suggestion cards based on the store's own data. On other pages it opens as a panel beside the page [S18][S19].
2. **Intent:** plain language, voice, suggestions when no chat is open, mentions of a product, order or customer, and "Target mode" to point at an element. It "uses the page you're on as context" [S18].
3. **Progress:** for several tasks it builds a to-do list and works through it; long tasks continue in the background and it notifies you when ready for review [S20][S21].
4. **Results:** in the real admin forms. "Fields that Sidekick fills in or changes are highlighted in purple" before you save [S21].
5. **Approval:** "Sidekick can't change your live store without your approval." Bulk changes are drafted into a "Store changes" card: review up to 3 examples ("Looks good"), then a table with "Show original", then "Publish all changes" or "Discard". The card stays in the chat as a record. Published changes cannot be undone automatically [S21][S18].
6. **Background:** proactive suggestion cards on Home; dismiss with a reason [S19].
7. **Rules:** skills and memory are managed by talking. "Sidekick doesn't have a menu that lists your skills"; you ask "List my skills" [S22][S23].
8. **Hidden:** no skills page, no skill picker (Sidekick loads the relevant one itself) [S22].

### Linear (official docs)
Agents appear in the normal assignee menu. You delegate an issue to an agent while a human stays the assignee and "remains responsible". Agent work is tracked "in the same ways you track other teammates". Guidance is written in a markdown editor with history, at workspace or team level [S24].

## 2. Cross-product patterns
1. **One input, no product choice up front.** Claude merged Chat and Cowork; ChatGPT uses one composer with a switcher; Sidekick is one field on every page [S6][S1][S18].
2. **The AI lives inside the workbench and knows the current page.** Sidekick, Fin in the inbox, Linear's assignee menu [S18][S15][S24].
3. **Specific suggestions as buttons, drawn from the user's own data.** Sidekick Home cards, Grok templates [S19][S10]; supported by NN/g [S26].
4. **Clarifying questions as small cards with a default.** Lovable's pick, Claude multiple choice, Sidekick [S12][S7][S18].
5. **Plan or to-do list first, for bigger jobs.** Lovable Plan view, Sidekick to-do list, Claude plan [S13][S21][S8].
6. **Progress folded to one line, detail on demand.** ChatGPT "Worked for…", Lovable activity cards, Fin "Show reasoning" [S1][S12][S15].
7. **The result is a real object beside the chat, editable directly.** Claude artifacts, Lovable preview, Sidekick's purple fields [S9][S12][S21].
8. **Draft, then review in a batch, then publish.** Sidekick Store changes, Fin draft replies, Lovable plans [S21][S15][S13].
9. **Approval appears inline at the moment of action, with two or three choices; autonomy is one switch in the composer.** Claude Auto/Manual, ChatGPT permissions control, Grok Always allow / Allow once / Deny [S8][S5][S11].
10. **Gate by reversibility, not by everything.** Deleting, paying, and contacting people always ask [S12][S8][S2].
11. **Undo and history hang off each response.** Lovable; Sidekick's card as a record [S12][S21].
12. **Recurring work is described once in chat, confirmed, and listed on one "Scheduled" page; each run is a conversation; notify by push or email.** ChatGPT, Claude, Grok [S2][S7][S10].
13. **Rules are plain sentences, edited by writing or talking, and checked for conflicts.** Fin Guidance, Sidekick skills, Linear guidance, Lovable Instructions [S16][S22][S24][S12].

## 3. Anti-patterns
1. **A generic chat box as the whole product.** "A chat interface is a very weak and generic form"; better to build a traditional UI and add AI to it (Karri Saarinen, Linear CEO; third-party opinion) [S25].
2. **Several AI entry points the user must choose between.** NN/g observed users confused by two chatbots on one site: "Users should not need to understand your internal system architecture" [S26]. Claude removed the same choice [S6].
3. **Vague "ask me anything" openings.** They set expectations the bot cannot meet; say what it can do, tailored to the page [S26].
4. **Every detail as a new chat message.** Users expected details to expand and collapse in place; a growing scroll loses context [S26].
5. **Agents that never ask a question, run slowly, and then stop to confirm.** NN/g's test found the agent "jumped immediately into the task"; keeping the user in the loop is needed for payments and personal data but "erodes the agent's value proposition" [S27].

My inference, not a sourced finding: none of the six products studied gives approvals, autonomy settings, a rulebook and an activity log their own pages. Approval is inline, autonomy is one switch, rules are sentences, and the log is the conversation itself.

## Sources (all opened 2 Dec 2026)
- [S1] "Use ChatGPT", ChatGPT Learn (OpenAI). https://learn.chatgpt.com/docs/use-chatgpt
- [S2] "Scheduled tasks in ChatGPT", OpenAI Help Center. https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt
- [S3] "ChatGPT agent", OpenAI Help Center. https://help.openai.com/en/articles/11752874-chatgpt-agent
- [S4] "Get started with ChatGPT Work", ChatGPT Learn. https://learn.chatgpt.com/docs/get-started-with-work
- [S5] "Permission modes", ChatGPT Learn. https://learn.chatgpt.com/docs/permission-modes
- [S6] "Claude Cowork and chat are one Claude", Claude Help Center. https://support.claude.com/en/articles/16761823
- [S7] "Schedule recurring tasks in Claude Cowork", Claude Help Center (search excerpt of the article, not a full read). https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork
- [S8] "Get started with Claude Cowork", Claude Help Center. https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork
- [S9] "What are artifacts and how do I use them?", Claude Help Center. https://support.claude.com/en/articles/9487310
- [S10] "Automations in Grok", grok.com news (date not shown). https://grok.com/news/grok-automations
- [S11] "Grok Release Notes", grok.com (entries to Oct 2026). https://grok.com/release-notes
- [S12] "Work with Lovable in the project chat", Lovable docs. https://docs.lovable.dev/features/projects/chat
- [S13] "Plan a change in Plan mode", Lovable docs. https://docs.lovable.dev/features/plan-mode
- [S14] "Manage Fin AI Agent's escalation guidance and rules" and "View Fin AI Agent's conversations from the Inbox", Intercom Help (search excerpts only). https://www.intercom.com/help/en/articles/12396892-manage-fin-ai-agent-s-escalation-guidance-and-rules
- [S15] "Ask a teammate for help with Fin's replies (Human in the Loop)", Intercom Help. https://www.intercom.com/help/en/articles/16198358-ask-a-teammate-for-help-with-fin-s-replies-human-in-the-loop
- [S16] "Provide Fin AI Agent with specific guidance", Intercom Help. https://www.intercom.com/help/en/articles/10210126-provide-fin-ai-agent-with-specific-guidance
- [S17] "Fin Procedures explained", Intercom Help. https://www.intercom.com/help/en/articles/12495167-fin-procedures-explained
- [S18] "Getting started with Sidekick", Shopify Help Center. https://help.shopify.com/en/manual/ai-powered-tools/sidekick/set-up
- [S19] "Sidekick suggestions", Shopify Help Center. https://help.shopify.com/en/manual/ai-powered-tools/sidekick/pulse
- [S20] "Sidekick", Shopify Help Center. https://help.shopify.com/en/manual/ai-powered-tools/sidekick
- [S21] "Getting help and guidance from Sidekick", Shopify Help Center. https://help.shopify.com/en/manual/ai-powered-tools/sidekick/help-and-guidance
- [S22] "Using skills with Sidekick", Shopify Help Center. https://help.shopify.com/en/manual/ai-powered-tools/sidekick/skills
- [S23] "Sidekick memory and personalization", Shopify Help Center. https://help.shopify.com/en/manual/ai-powered-tools/sidekick/memory
- [S24] "Agent platform", Linear Docs; plus "Assign and delegate issues" (search excerpt). https://linear.app/docs/agents-in-linear
- [S25] Karri Saarinen, "Design for the AI age", 7 Apr 2025 (third-party opinion). https://karrisaarinen.com/posts/design-for-the-ai-age/
- [S26] "10 Guidelines for Designing Your Site's AI Chatbots", Nielsen Norman Group (date not captured; third-party research). https://www.nngroup.com/articles/ai-chatbots-design-guidelines/
- [S27] "Initial Impressions of ChatGPT's Agent: Successful, Shaky, and Slow", Nielsen Norman Group, 2025 (third-party; one tester, on the now-retired agent mode). https://www.nngroup.com/articles/impressions-chatgpt-agent/
