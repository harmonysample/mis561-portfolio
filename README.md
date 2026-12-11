# ABOUT ME
Harmony Sample | Aspiring Business Analyst | I am a student-athlete at the University of Arizona, where I am pursuing a Master of Science in Business Analytics (MSBA) while competing on the women’s volleyball team. I earned my B.B.A. in Strategic Management from the University of Notre Dame, with minors in Business Technology and Marketing. As both a graduate student and Division I athlete, I have developed strong leadership, teamwork, time management, and problem-solving skills. My professional interests include consulting, strategy, product management, and data analytics, and I am passionate about using data-driven insights to solve complex business challenges. | Profile - harmony.sample | Tableau Public | Harmony Sample | LinkedIn 

# FEATURED WORK
1. Card Growth Analysis: Wildcat Rewards Pilot

Audience: Jordan Ellis, VP of Card Growth, Bear Down Bank

Business question: Which group of existing customers should receive the Wildcat Rewards pilot mailing, and how many qualify under Credit Risk's guardrails at the 670 FICO cutoff?

Recommendation: Mail the pilot to eligible customers in the Southwest (Texas, Colorado, Nevada, Utah, and New Mexico).

Key number: 44% of Southwest customers qualify (97 of 221), compared with 17% everywhere else (310 of 1,779). Texas holds 68 of the 97 eligible customers.

Design choice: A sorted horizontal bar chart of eligible customers by state, with each state's eligibility rate labeled on its bar. I rejected a bubble chart because circle sizes are hard to compare, and a rates-only bar chart because it made Colorado (13 eligible customers) look like the strongest market and hid Texas's volume.

What I'd change: Set a minimum customer count before ranking states by eligibility rate, so a small state doesn't look stronger than the data supports.

View the workbook

2. Account Profitability and Service Tiers

Audience: Marcus Reyes, VP of Sales, Southwest Office Solutions

Business question: Where is Southwest losing the most money on its accounts, and which one change should it fund in the FY2026 account service policy?

Recommendation: [Your final recommendation, e.g., lower the cost to serve Inside Sales accounts]

Key number: Inside Sales is the only tier that loses money after cost to serve: -$16,821.86 across 359 accounts, or about -$47 per account.

Design choice: [One sentence on your final chart and the alternative you rejected]

What I'd change: Look for new variables I could create from the data to deepen the analysis.

View the workbook

3. Product Profitability: Margin Recovery Plan

Audience: Anita Reyes, VP of Merchandising, Southwest Office Solutions

Business question: Which product subcategory should go on next year's margin recovery plan?

Recommendation: Put Tables on the margin recovery plan.

Key number: Tables runs a -8% profit margin, the deepest loss of any subcategory. The next-lowest, Supplies and Bookcases, sit at -3%.

Design choice: A sorted horizontal bar chart ranking every subcategory by profit margin, with Tables highlighted in red against gray. Margin is calculated as SUM(Profit) / SUM(Revenue), so it is a ratio of totals rather than an average of row-level percentages.

What I'd change: Start earlier, so I could spend more time testing visualization options for the explanatory chart.

View the workbook

# MORE WORK
Card Portfolio Review: Contactless Readiness (Tableau): Identified which non-contactless cards Bear Down Bank should replace early, how many there are, and what it will cost.

Power BI Training Story (Tableau): A Tableau story summarizing my DataCamp Power BI training.

Data Storytelling Work Sample (Adobe Express): A one-page brief recommending that Renee Castillo replace 440 non-contactless cards now for $3,520 and let the other 1,253 renew on schedule. PDF · Adobe Express

Product Pitch (Adobe Express): A pitch deck asking Renee Castillo to approve a six-week first phase replacing those 440 cards. PDF · Adobe Express

# TRAINING & CREDENTIALS
DataCamp: Power BI (folder)

Introduction to Power BI (September 30, 2026)
Introduction to DAX in Power BI (October 5, 2026)
Data Visualization in Power BI (October 11, 2026)

Adobe Express (folder)

Data Storytelling with Adobe Express (November 2, 2026)
Product Pitch with Generative AI in Adobe Express (November 18, 2026)

# HOW I USE AI
I use AI tools like Claude and Adobe Firefly to critique my dashboards against Storytelling with Data principles, brainstorm action titles and layouts, and walk me through unfamiliar steps in Tableau. I don't rely on AI for the analysis itself: every number, calculation, and final design decision is mine, and I check each AI suggestion against my data before using it. (AI folder)

# COURSE LOG
Introduction to Power BI (September 30, 2026)

Power BI Training Story

Introduction to DAX in Power BI (October 5, 2026)

Power BI Training Story

In Flex 3, I built a calculated field in Tableau called Profit Margin (%) using the Num Order Info table (SUM([Profit])/SUM([Revenue])) to compare subcategory performance in my applied chart. In Power BI, I would build this as a measure, Profit Margin (%) = DIVIDE(SUM('Num Order Info'[Profit]), SUM('Num Order Info'[Revenue])), because margin is a ratio of totals, and averaging row-by-row percentages across a subcategory or region gives the wrong answer. With a measure, Anita can filter margin by category, region, or month accurately and answer her own follow-up questions without waiting for a new report.

Data Visualization in Power BI (October 11, 2026)

Power BI Training Story

In Power BI, I would rebuild my Flex 3 subcategory margin view as a table with conditional formatting on the margin column. Any subcategory losing money would show up in red right in the table Anita already reads, so she wouldn't need a separate chart. I would calculate margin with the DAX measure DIVIDE(SUM('Num Order Info'[Profit]), SUM('Num Order Info'[Revenue])), so it is always total profit divided by total revenue and stays accurate as Anita filters by category, region, or month.

Choosing tools at Southwest: I would use Excel for small tables that colleagues need to edit themselves. I would use Tableau for designed presentations where I control each interaction through dashboard actions. I would use Power BI for recurring reports and exploratory work, because measures and default cross-filtering let readers answer their own follow-up questions. My gap is that I have never published to the Power BI Service. To close it, I will publish my margin report to a Service trial workspace.

Data Storytelling with Adobe Express (November 2, 2026)

Work sample for Renee Castillo, Director of Card Operations at Bear Down Bank: replace 440 non-contactless cards now for $3,520, and let the other 1,253 renew on schedule.

Work sample (PDF) · Adobe Express

Design choice: I used a quarterly bar chart that splits the 1,253 cards renewing by March 2027 from the 440 that won't, because Renee needs to see why the cutoff is where it is. I considered the monthly timeline from my Tableau analysis, but 48 bars slowed the reader down.

AI use: I used Claude (Opus 5.5) on November 2–3, 2026 to generate logo concepts for Elpmas Solutions, mock up a page layout, and walk me through building my quarterly bar chart in Tableau.

Anthropic. (2026). Claude (Opus 5.5) [Large language model]. https://claude.ai

Prompts:

"can you create a logo for elpmas solutions? Hex colors: Arroyo Blue - HEX: #106AB1 ; Rain - HEX: 81CEEB; fonts: Garamond Premier Pro ; Hepta Slab; make it creative and make it with the letters "ES""
"can you just build a layout of wht the one pager should look like so i have an idea"
"can you walk me through step by step how to build a quarterly bar chart in tableau"
Product Pitch with Generative AI in Adobe Express (November 18, 2026)

Pitch to Renee Castillo, Director of Card Operations at Bear Down Bank: approve a six-week first phase to replace 440 non-contactless cards this quarter and track the other 1,253 through renewal.

Pitch deck (PDF) · Adobe Express

Toughest objection: "Why spend $3,520 now when every card will renew on its own eventually?" Slide 3 answers it: none of the 440 cards renew before April 2027, and 211 of them not until October 2027 or later, so waiting would leave them unable to tap for a year or more.

AI use: Claude (Opus 5.5), November 18, 2026, to brainstorm action titles and a slide layout. Adobe Firefly, November 18, 2026, to generate an image of a contactless card. I didn't use the image because Firefly kept adding random numbers and logos.
