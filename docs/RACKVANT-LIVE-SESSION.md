# Lucas for RackVant: live working model and session brief

Added 20/12/2026. Lucas is the white-labelled CRM for RackVant (pallet racking visual inspections). This folder holds the
clickable working model used to design Lucas live with the business owner, and the brief for running that session.
Everything in the model is fictional: made-up warehouses, inspectors, invoices and amounts.

## The working model (`live-model/index.html`)
One self-contained page, no build step. Open it in a browser, or use the hosted copy on claude.ai while editing live.

| View | What it shows |
|---|---|
| Owner | Morning screen: red parts to call today, amber parts open, money owed, next inspection, every site with its green/amber/red counts |
| Inspector | Site → bay → part (upright, beam, brace, base plate, safety lock). Rate green, amber or red; the action appears; attach a photo |
| Report | Visual inspection report with only the amber and red findings, what to do for each, next routine inspection. States plainly it is not a structural engineering assessment or load-capacity certification |
| Invoices | Paid, due and overdue invoices; re-inspection reminders 14 days before each visit |
| Changes box | Every change requested during the session, saved with the time and the screen it was asked on; Copy all exports the list |

Flow strip across the top: enquiry → quote → accepted → booked → inspected → reviewed → invoiced → re-inspect.
Brand placeholder: RackVant blue `#214fe5`, ink `#111820`, Inter. Swap in the owner's logo and colours when supplied.

## How the live session runs
1. Open the model beside a Claude chat on one screen, with the owner beside you.
2. The owner talks; Claude edits the page and it reloads in seconds with the change. Typed values survive the reload.
3. Every request also goes into the Changes box. That list, plus the answers below, is the spec for the real build.

## Grill questions (one at a time, each with a recommendation)
1. Walk through the last real inspection, from the first call to getting paid. Where did it hurt?
2. How are sites, runs, bays and parts labelled on the warehouse floor today?
3. What makes a part amber rather than red, and how fast must each be fixed?
4. Who reads the report: the site manager, head office, an insurer?
5. What does the current report look like? Is there one worth matching?
6. How is an inspection priced: per bay, per site or per hour?

## Rules the model and the real build keep
- Visual inspection only: never claim structural engineering, certification or load capacity.
- The standard is named as the business owner identifies it; no unverified credentials or experience claims on screen.
- Australian first, with a New Zealand toggle in the real build.
- Fictional data until the owner supplies real data; client data never goes into this public repo.
- Each client brings their own AI key (BYOK).

## Next build steps after the session
1. Turn the Changes list and answers into a one-page spec.
2. Build Lucas on the RestoreAssist white-label work (asset register: site → run → bay → component; per-component G/A/R with
   photo and due-by date; racking report with no certification claims; re-inspection reminders; subcontractor insurance register).
3. Test the full flow (enquiry to re-inspection reminder) with fictional data, then a real pilot only with the owner's approval.
