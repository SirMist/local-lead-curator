[Local Lead Curator](https://apify.com/sfo_sfo/local-lead-curator?fpr=data)

Google Maps Local Lead Curator with Contact Enrichment

Extract local business leads from Google Maps and automatically enrich them with contact details like emails, phone numbers, and contact pages.

This actor is designed for sales, outreach, and lead generation workflows. It collects clean, structured data and outputs a polished CSV ready for immediate use.

No scraping setup required — just enter a search query and location.

---

## What this actor does

- Searches Google Maps for businesses (e.g., "dentist", "preschool", "video game store")
- Collects:

- Business name
- Address
- Phone number
- Website
- Visits each website to extract:

- Emails
- Contact names
- Contact titles
- Contact forms
- Outputs a clean CSV with ready-to-use leads

---

## Output

Each row includes:

- name
- phone
- website
- email
- contact (person)
- title
- address
- category
- distance
- outreachReady (true/false)
- outreachPath (email / phone / form)
- mapsUrl (clickable Google Maps link)

The dataset is optimized for Excel and CRM import.

---

## Input

- query (string)

Example: "dentist", "preschool", "church school"
- originAddress (string)

Example: "Ashburn, VA"
- radiusMiles (number)

Search radius in miles
- requirePhoneOrWebsite (boolean)

Only return leads with contact info
- excludeHomeDaycare (boolean)

Filters out residential/daycare-type businesses
- enrichWebsiteContacts (boolean)

Visit websites and extract emails/contact info
- maxLeadsToEnrich (number)

Limit how many sites to crawl
- maxWebsitePages (number)

Max pages per site to crawl
- businessNameMustInclude (array, optional)

Filter results by keywords

Example: ["school", "academy"]

---

## Use cases

- Local lead generation
- Sales prospecting
- Marketing outreach
- Agency client acquisition
- Business research

---

## Notes

- Some websites block automated access (e.g., large retail chains). In those cases, enrichment may be limited.
- Results depend on Google Maps availability and website structure.
- Contact names and titles are best-effort extracted and may not always be available.

---

## Tips

- Use broader queries (e.g., "dentist") for more leads
- Use businessNameMustInclude for precision targeting
- Enable enrichment for higher-quality outreach data

This actor provides best-effort public contact enrichment and does not guarantee a personal email for every business.