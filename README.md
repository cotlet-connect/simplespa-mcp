# SimpleSpa API integration and MCP server: connect SimpleSpa to ChatGPT, Claude and any AI agent

**SimpleSpa API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your SimpleSpa account.** SimpleSpa has no official MCP server for your account and no ChatGPT or Claude app; its Enterprise API is by request and approval (checked 28 Nov 2026). Cotlet.dev connects your own signed-in SimpleSpa account to any AI agent, so you ask in plain words and the AI helps you list overdue regulars to win back, find birthdays, spot unconfirmed online bookings, watch package credits that expire, add up staff commission and check forms before tomorrow.

## What you can ask

> List regular clients who are overdue for their next visit, ranked by how much they spend, and draft a win-back message for each. Send nothing yet.

> Who has a birthday in the next 14 days? Draft a short birthday offer for each and put the list in a sheet.

> Which online bookings for the next 3 days are still unconfirmed? List the client, service and staff member.

> List clients with remaining package credits that expire in the next 30 days, with the credits left and the last visit.

> Calculate each staff member's commission and tips for the last pay period and list the services behind it.

## What owners and managers of salons, spas, massage studios and med spas who run the SimpleSpa back office ask their AI to do in SimpleSpa

From owners and managers of salons, spas, massage studios and med spas who run the SimpleSpa back office' posts on Reddit, forums, review sites and the SimpleSpa help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| We miss you list | "List regular clients who are overdue for their next visit, ranked by how much they spend, and draft a win-back message for each. Send nothing yet." | Weekly |
| Birthdays this month | "Who has a birthday in the next 14 days? Draft a short birthday offer for each and put the list in a sheet." | Monthly |
| Online bookings waiting for confirmation | "Which online bookings for the next 3 days are still unconfirmed? List the client, service and staff member." | Daily |
| Package and membership balances | "List clients with remaining package credits that expire in the next 30 days, with the credits left and the last visit." | Monthly |
| Staff commission for the pay period | "Calculate each staff member's commission and tips for the last pay period and list the services behind it." | Your own endpoint, called from a sheet or n8n |
| Low stock and vendor order | "Which retail products are below their reorder level? Draft an order for each vendor. Create nothing yet." | Weekly |
| Gift card balances | "Show gift cards and gift certificates with a balance, their expiry dates and the total I still owe in services." | When you ask |
| Forms not filled before tomorrow | "Which clients with appointments tomorrow have not completed their intake or consent form? List them with the form name." | Daily |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## SimpleSpa API

SimpleSpa has an Enterprise API that you request and SimpleSpa approves, and it may cost extra for each location; its documentation site has an MCP that only searches the documentation (checked 28 Nov 2026). With Cotlet.dev you build your own SimpleSpa API: show your AI agent a job once in your signed-in SimpleSpa account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/simplespa

Endpoints you can build in a few minutes (none of them exists until you build it):

- `at-risk-clients`: Regular clients overdue for their next visit, ranked by spend
- `staff-commission`: Commission and tips per staff member for a pay period
- `low-stock-products`: Products below their reorder level by vendor
- `client-messages`: Send a message to a client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/at-risk-clients`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its SimpleSpa tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"simplespa":{"command":"uvx","args":["simplespa-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t simplespa-mcp .
docker run -i --rm -e COTLET_API_KEY simplespa-mcp
```

Tools: `simplespa_guide`, `simplespa_status`, `simplespa_open`, `simplespa_read`, `simplespa_click`, `simplespa_type`, `simplespa_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install simplespa-mcp        # or run it once: uvx simplespa-mcp connect
simplespa-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 simplespa_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 simplespa_agent.py status    # is SimpleSpa ready in your Cotlet.dev account
python3 simplespa_agent.py guide     # SimpleSpa screens and sign-in link
python3 simplespa_agent.py read      # open SimpleSpa, read the page, close the browser
python3 simplespa_agent.py tools     # list Cotlet.dev tools
python3 simplespa_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in SimpleSpa

These are real jobs SimpleSpa users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in SimpleSpa account.

### Clients and win-backs

#### Can ChatGPT or Claude build my we miss you list in SimpleSpa and write a win-back message for each client?

Yes. SimpleSpa has a Client At-Risk report on its own. With Cotlet, ChatGPT or Claude reads it in your signed-in account, ranks the overdue regulars by spend and drafts a message for each. Nothing is sent until you say yes.

Ask your agent: "From the SimpleSpa Client At-Risk report, list regular clients overdue for their next visit, ranked by spend, and draft a win-back message for each. Send nothing yet."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get the overdue clients by email.

#### Can ChatGPT or Claude handle birthdays this month in SimpleSpa and draft an offer for each client?

Yes. SimpleSpa shows birthdays on the Dashboard. With Cotlet, your agent reads that list, drafts a short birthday offer for each client and can put the names in a Google Sheet signed in in the same Cloud Browser. Nothing is sent until you say yes.

Ask your agent: "List SimpleSpa clients with a birthday in the next 14 days, draft a short birthday offer for each and put the list in a sheet."

As an API endpoint: Yes. Save the birthday list as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

### Bookings and forms

#### Can ChatGPT or Claude list the online bookings waiting for confirmation in SimpleSpa?

Yes. With Cotlet, ChatGPT or Claude reads the Dashboard overview and the calendar in your signed-in SimpleSpa account and lists the online bookings of the next 3 days that are still unconfirmed, with the client, the service and the staff member. Confirming them waits until you say yes.

Ask your agent: "List the SimpleSpa online bookings for the next 3 days that are still unconfirmed, with client, service and staff member. Change nothing."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list by email.

#### Can ChatGPT or Claude find clients who have not filled their form before tomorrow in SimpleSpa?

Yes. With Cotlet, your agent opens tomorrow's appointments in SimpleSpa, checks the Forms on each one and lists the clients who have not completed their intake or consent form, with the form name. Sending a form again waits until you say yes.

Ask your agent: "Which SimpleSpa clients with appointments tomorrow have not completed their intake or consent form? List them with the form name."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier to get the list by email.

### Packages and gift cards

#### Can ChatGPT or Claude check package and membership balances in SimpleSpa?

Yes. With Cotlet, ChatGPT or Claude opens the Packages tab of each client in your signed-in SimpleSpa account and lists those with credits left that expire in the next 30 days, with the credits left and the last visit. It only reads.

Ask your agent: "List SimpleSpa clients with package credits left that expire in the next 30 days, with the credits left and the last visit."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every month from n8n, Make or Zapier.

#### Can ChatGPT or Claude show gift card balances in SimpleSpa?

Yes. With Cotlet, your agent reads the Gift Cards in your signed-in SimpleSpa account and lists the gift cards and gift certificates with a balance, their expiry dates and the total you still owe in services. It only reads.

Ask your agent: "Show SimpleSpa gift cards and gift certificates with a balance, their expiry dates and the total I still owe in services."

### Staff and stock

#### Can ChatGPT or Claude work out staff commission for the pay period in SimpleSpa?

Partly. SimpleSpa has a Commissions tab for each staff member and Staff Reports. With Cotlet, ChatGPT or Claude reads them for the last pay period and lists commission and tips per person with the services behind it. Payroll stays in your hands.

Ask your agent: "From SimpleSpa Staff Reports, calculate each staff member's commission and tips for the last pay period and list the services behind it."

As an API endpoint: Yes. Save the calculation as an endpoint in Cotlet that returns commission per staff member as JSON, and call it every pay period from n8n, Make or a script.

#### Can ChatGPT or Claude check low stock and draft a vendor order in SimpleSpa?

Yes. With Cotlet, your agent reads Products and Inventory in your signed-in SimpleSpa account, lists the retail products below their reorder level and drafts an order for each vendor. Nothing is created until you say yes.

Ask your agent: "Which SimpleSpa retail products are below their reorder level? Draft an order for each vendor. Create nothing yet."

As an API endpoint: Yes. Save the low-stock list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier.

## Questions from SimpleSpa users

**Does SimpleSpa have an API?**

SimpleSpa has an Enterprise API that you request and SimpleSpa approves, and it may cost extra for each location; its documentation site has an MCP that only searches the documentation (checked 28 Nov 2026). With Cotlet.dev you build your own SimpleSpa API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/simplespa

**How do I connect SimpleSpa to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to SimpleSpa once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no SimpleSpa API key.

**Is there a way to use Claude with SimpleSpa?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own SimpleSpa account.

**Is there a SimpleSpa MCP server?**

SimpleSpa has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own SimpleSpa account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does SimpleSpa have an API or MCP server I can use for my business?**

SimpleSpa has an Enterprise API that you request and SimpleSpa approves, and it has no official MCP server for your account (checked 28 Nov 2026). Its documentation MCP only searches the docs. Cotlet.dev works in your SimpleSpa account in a browser, with no API.

**Can ChatGPT or Claude book clients in SimpleSpa?**

Clients can ask an assistant to read your public booking page and open a pre-filled booking link. For your own back office work, Cotlet.dev works in your signed-in account, and changes wait for your approval.

## Find it on

- [SimpleSpa on Cotlet.dev](https://cotlet.dev/integrations/mcp/simplespa?utm_source=github&utm_medium=readme&utm_campaign=simplespa&utm_content=find)
- [PyPI package simplespa-mcp](https://pypi.org/project/simplespa-mcp/)
- [Odel](https://odel.app/modules/cotlet/simplespa)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/simplespa/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [TimeTap MCP](https://github.com/cotlet-connect/timetap-mcp)
- [Tattoodo Books MCP](https://github.com/cotlet-connect/tattoodo-mcp)
- [Ovatu MCP](https://github.com/cotlet-connect/ovatu-mcp)
- [SalonUltimate MCP](https://github.com/cotlet-connect/salonultimate-mcp)
- [SalonIQ MCP](https://github.com/cotlet-connect/saloniq-mcp)
- [Noterro MCP](https://github.com/cotlet-connect/noterro-mcp)
- [Reservio MCP](https://github.com/cotlet-connect/reservio-mcp)
- [Appointedd MCP](https://github.com/cotlet-connect/appointedd-mcp)
- [Shortcuts Software MCP](https://github.com/cotlet-connect/shortcuts-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/simplespa?utm_source=github&utm_medium=readme&utm_campaign=simplespa

Start free: https://cotlet.dev/signup?app=simplespa&utm_source=github&utm_medium=readme&utm_campaign=simplespa
