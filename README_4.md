# Strat Ab Regional Report

A Claude artifact that reports Strategic AB (accountant and bookkeeper) activity, FY27 pipeline and closed-won revenue by region, refreshable live from Salesforce.

Owner: Dan McHugh (GSO Sales Operations)
Link: https://claude.ai/artifact/XRBHKyvQduXmEoMkWfFvXx
Current version: 2 (adds the Salesforce refresh button), published 26 Nov 2026

## What the report shows

Region tabs across the top switch every section between All Regions, UK, US, AU, Canada, APAC, South Africa and EMEA. Each view has six KPI tiles: Strategic AB accounts, calls in the trailing 12 months (TTM), meetings (TTM), open FY27 opportunities (count and amount), closed FY27 opportunities (count and amount), and closed-won revenue (TTM, with deal count). Below the tiles are a calls-versus-meetings bar chart, a closed-won revenue bar, a revenue-by-stage chart for FY27 opportunities with a matching detail table, and two 13-month trend charts, one for activity and one for closed-won revenue. A notes section at the bottom explains how the figures shown were produced, and it changes depending on whether you are looking at the original snapshot or a live refresh.

## Where the numbers come from

Until someone presses the refresh button, the page shows the original snapshot generated on 6 Oct 2026, which was ported unchanged from the old live artifact. That snapshot matched accounts by name and owner and used an earlier activity definition. Its own notes, shown on the page, describe it.

After a refresh, the numbers come straight from Salesforce Production and are saved to the page, so everyone who opens it sees the most recent refresh along with its date and time.

The account list is the "H1 FY27 Strat ABs" Google Sheet in Dan's Drive (2,063 accounts across UK 742, US 668, AU 495, CA 155, and one each in APAC, EMEA and ZA). A copy of each account's GUID and market was embedded in the page on 26 Nov 2026 from the sheet as last edited on 5 Oct 2026. The page does not read the sheet live.

## Refreshing the data

Press **Refresh from Salesforce** in the top right. The page runs about 60 small read-only SOQL queries against Salesforce using your own Salesforce Production connector. This takes around a minute, with a progress bar and a counter. The first time, claude.ai asks you to allow Salesforce Production for this page. When the refresh finishes, the charts and tiles update, and the result is saved for every other viewer.

To refresh, you need to open the page in claude.ai with the Salesforce Production connector connected (Settings → Connectors). Viewers without it can still read the latest saved refresh, but the button won't work for them, and the page tells them why. A refresh only counts what the person running it can see in Salesforce, so it's best run by someone with full visibility of the Strategic AB accounts.

If a refresh fails, the figures on screen don't change and a message explains what went wrong and how to fix it. The common cases are: the connector has lapsed (reconnect it in Settings → Connectors), the connector isn't added at all, Salesforce access wasn't allowed for this page (press Refresh again and choose Allow), or Salesforce didn't respond in time (wait a minute and try again).

## Methodology (live refresh)

**Account matching.** Each GUID on the master list is matched to Salesforce Account.External_Id__c (the "Account GUID" field). Region comes from the Market column on the master list, not from Salesforce. The Strategic AB Accounts tile shows how many GUIDs matched. Where some didn't match, it also shows the list total underneath. Unmatched accounts add nothing to any figure.

**Trailing 12 months.** The window runs from the same date one year ago up to the day of the refresh. The monthly charts cover the 13 calendar months the window touches, so the first and last months are partial.

**Calls and meetings.** Tasks related to a matched account with Type = "Call" (calls) or Type = "Meeting" (meetings), counted by activity date within the window. Task status is not filtered. This definition was chosen on 26 Nov 2026 and differs from the 6 Oct snapshot, so activity counts are not comparable between the two. For example, Canada showed 308 calls and 9 meetings in the snapshot, against roughly 650 and 577 under the new definition for the same period.

**FY opportunities.** Opportunities on matched accounts with a close date inside the current Xero financial year (1 April to 31 March; FY27 = 1 Apr 2026 to 31 Mar 2027), grouped by stage and split into open and closed. The FY label and dates roll forward on 1 April each year.

**Closed-won revenue.** Won opportunities on matched accounts with a close date in the trailing 12 months.

**Amounts.** All amounts are Salesforce aggregate SUM(Amount). In this multi-currency org they may be corporate-currency-converted values rather than each opportunity's own currency.

## Maintenance

**Updating the account list.** When the master list changes (for example, for H2), ask Claude to re-embed the GUIDs from the sheet and republish the page to the same link. The refresh logic doesn't need to change.

**Changing definitions.** The activity, FY and closed-won rules are the four SOQL queries in the page's `refreshFromSalesforce` function. Changing any of them means republishing the page.

**Clearing a bad refresh.** The saved refresh is one document, `reports/latest`, in the artifact's database. Deleting it returns everyone to the 6 Oct snapshot until the next refresh, and running a fresh refresh replaces it.

## Technical notes

The page is a single HTML file using Chart.js 4.5.0 from the jsDelivr CDN. It declares two runtime capabilities: `mcp`, which can only call the `soqlQuery` tool on Salesforce Production, and `db`, which holds the saved refresh. Queries run in batches of 200 accounts per market, four at a time, retrying a call once only when the connector marks the failure as retryable. Because Salesforce doesn't allow month functions on Task.ActivityDate, activity is grouped by day and rolled up into months in the page. The last viewed region tab is remembered per viewer in browser storage.

## Sharing and data

The page is currently shared with everyone at Xero who has the link. It contains the master list's account GUIDs and markets, plus whatever figures the latest refresh saved. Check the Share menu before giving the link to anyone outside the organization. Links to the old live artifact still open the old version.
