# MIA Medical Intel: the mia-workflow skill for Grok

MIA Medical Intel is a professional research application for medical literature, clinical trials, drug labels and safety data. This repository holds its Grok skill, `mia-workflow`, used by MIA Bot. The skill tells Grok when to use MIA Medical Intel and how to work with the MIA Medical Intel connector. The MIA Medical Intel method itself is not in this repository. It runs on the MIA Medical Intel method server, a licensed method server, so the method stays current without you reinstalling anything.

Only de-identified research belongs here. Do not send protected health information or patient identifiers.

Using MIA Medical Intel needs a MIA Medical Intel licence. Get one at [medicalintel.org](https://medicalintel.org). Your licence key arrives by email with the setup steps.

For research use only. Not medical advice, diagnosis or treatment, and not a substitute for review by a qualified clinician. Only de-identified research belongs here. Do not send protected health information or patient identifiers.

## What's in this repository

```
skills/mia-workflow/SKILL.md   the mia-workflow skill, thin setup version 0.1.0
README.md                           this setup guide
LICENSE                             terms for this repository
assets/icon.png                     the MIA Medical Intel icon (256 x 256)
assets/icon-dark.png                the same icon for dark backgrounds
.gitignore
```

## What you need

- A MIA Medical Intel licence key, from [medicalintel.org](https://medicalintel.org).
- A Grok account. Grok Bot needs a Grok plan that includes Bots. On grok.com, the connector and skill can also be added to a chat directly.
- About five minutes to connect MIA Medical Intel and add the skill.

Never paste your licence key into a chat. Enter it only in the connector's key field.

## 1. Add the MIA Medical Intel connector

Templates and skills do not carry connectors or keys, so you connect the server yourself:

1. Open your connectors settings (on grok.com: **Connect Apps**, then **Add MCP Server**; in Grok Bot, the Bot's connector settings).
2. Name: `MIA Medical Intel`
3. Server URL: `https://method.medicalintel.org/mcp`
4. Add an HTTP header:
   - Key: `Authorization`
   - Value: the word `Bearer`, one space, then your licence key, all on one line. Enter it from your licence email; never type it into a chat.
5. Save the connector.

On Grok Business or Enterprise, an admin may have to add a custom connector first.

## 2. Add the skill

Open `skills/mia-workflow/SKILL.md` and copy its whole contents, including the three lines at the top between the `---` markers. In Grok, open **Skills**, then **New Skill**, name it `mia-workflow`, paste the description from the top of the file into Description, and paste the skill text into Instructions.

If you added MIA Bot from its template link, the skill is already included; you only need to connect the server.

## 3. Use it

Ask a question about medical, biotech and medico-legal literature, trials, safety data and exhibits (research use). MIA Medical Intel works through its method server and shapes the answer for your review.

On plans where connectors are attached per chat, start each chat by adding MIA Medical Intel: **+ > Connectors > MIA Medical Intel**, or **+ > Skills > mia-workflow**.

## What the connector sends

The connector receives the tool selected and the arguments your assistant sends, such as research topics, study identifiers, bibliographic references, medicine names and aggregate figures. The server does not keep a prompt history. Audit and lookup logs are kept for 12 months. See [medicalintel.org/privacy](https://medicalintel.org/privacy).

Only de-identified research belongs here. Do not send protected health information or patient identifiers.

## Disclaimer

For research use only. Not medical advice, diagnosis or treatment, and not a substitute for review by a qualified clinician. Only de-identified research belongs here. Do not send protected health information or patient identifiers.

## Support

Support: [medicalintel.org](https://medicalintel.org) or support@federatedintel.ai.
