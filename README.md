# Precise Ads

**Find the money leak. Warm the leads.** A five-step, consent-first tool for admissions marketing teams in Indian private higher education and edtech.

**Live tool:** https://riddhi-mazumdar.github.io/precise-ads/

Demo data is loaded at every step, so you can click through the whole tool before connecting anything of your own.

## The five steps

| Step | What you do | What you get |
|---|---|---|
| 1. Connect your data | Tick your ad platforms (Google Ads, Meta Ads, LinkedIn Ads), enter each ad account ID and upload last week's campaign report. Add your Microsoft Clarity project ID and Data Export API token. | Spend per campaign, joined to the website visits from that campaign via `utm_campaign` |
| 2. Find the money leak | Read the leak; add campaigns to your action list | Weekly leak in rupees, a 30-day projection, CPL, and low-signal share per campaign |
| 3. See what visitors want | Review the concern mix and this week's precision plays | Plays with their rupee or lead impact and the formula behind them, plus a budget allocator |
| 4. Reply to enquiries | Open an enquiry, check the pathway and concern, edit the draft, tick and send | A concern-matched first reply built from verified facts that never mentions browsing |
| 5. Act and track | Tick what you applied; download reports | Savings shown as measured or estimated; leak report, action list and activity log as CSV files |

## The ideas behind it

- **Point of landing.** The minutes between an enquiry and the first reply. The tool reads the applicant's main concern, drafts a reply from verified facts and hands it to a counsellor.
- **Five concerns.** Cost and affordability, career outcomes, comparative fit, relocation and campus life, and eligibility and admission. These are read from page paths using simple, readable rules.
- **Lead warming in AIDA.** An enquiry means attention and interest are already won. The first reply should build desire by answering the concern, before asking for action.
- **Relevance without revelation.** Use the consented signal to choose what the reply says, but never tell the applicant that their browsing was watched.
- **DPDP Act 2023 and Rules 2025.** Browsing data is used only for adults on your own form who ticked an unticked personalisation box. Under-18s, unknown ages, declined consent and portal leads get programme-only replies (Section 9(3)). Page paths are deleted after sending.
- **Rules decide, AI only rewords, a person sends.** Every rupee figure is deterministic and its formula is shown. Gemini is optional and its output is checked again.

## Connecting real data

- **Ad platforms.** Export the last 7 days of campaign data as CSV, in INR:
  - Google Ads needs Campaign, Cost, Clicks and Conversions.
  - Meta Ads Manager needs Campaign name, Amount spent (INR), Link clicks and Results.
  - LinkedIn Campaign Manager needs Campaign Name, Total Spent, Clicks and Leads.

  Sample files are in [`samples/`](samples/). A live API connection (Google Ads API, Meta Marketing API) needs a server and is planned for the next version. This page never asks for ad-account passwords.
- **Microsoft Clarity.**
  1. Install the consent-first snippet shown in step 1.
  2. Tag every paid link with `utm_campaign` set to the exact campaign name.
  3. Create a token in Clarity → Settings → Data Export, then press **Fetch from Clarity**.

  Browsers often block this API call. If yours does, run the curl command shown in the tool and paste or upload the JSON. Clarity allows 10 pulls per project per day, covering the last 1–3 days.
- **Content library.** Replace the sample facts for the fictional "Northfield School of Management" with your own verified facts.

## How the numbers are calculated

- Low-signal share = (bot sessions + sessions on pages that match no concern) ÷ all Clarity sessions for the campaign
- Weekly leak = weekly spend × low-signal share; 30-day projection = weekly leak × 4.3
- CPL = spend ÷ leads (from the ad report)
- Scale play: extra concern visitors = added budget ÷ ₹1 lakh × concern visitors per ₹1 lakh, with a 30% fall-off as the lower bound

## Limits

This is a research prototype. The leak is an estimate, because Clarity reports traffic by page, not by session. The URL rules assume a conventional website structure and should be adjusted for each institution. The tool runs entirely in the browser and keeps tokens in the open tab only.

## Background

Research prototype by Riddhi Mazumdar. The first version was built at the Department of Management Studies, IIT Delhi, under the supervision of Prof. Biswajita Parida, and is kept at [`mba-version.html`](mba-version.html). An earlier version was reviewed by six admissions marketing practitioners. This version responds to their feedback: it shows its working, connects to the ad platforms institutions already use, and adds consent, age routing and human sign-off.
