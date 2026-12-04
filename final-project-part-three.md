| [home page](https://imsh4ron.github.io/dataviz-portfolio/) | [data viz examples](https://imsh4ron.github.io/dataviz-portfolio/dataviz-examples) | [critique by design](https://imsh4ron.github.io/dataviz-portfolio/critique-by-design) | [final project I](https://imsh4ron.github.io/dataviz-portfolio/final-project-part-one) | [final project II](https://imsh4ron.github.io/dataviz-portfolio/final-project-part-two) | [final project III](https://imsh4ron.github.io/dataviz-portfolio/final-project-part-three) |

[← Back to portfolio home](https://imsh4ron.github.io/dataviz-portfolio/)

# Final Project Part III: Is Your Data Job Offer a Good One?

## The final data story

**[Read my published Carnegie Mellon Shorthand story](https://carnegiemellon.shorthandstories.com/is-your-data-job-offer-a-good-one/index.html)**

My final project helps international graduate students put U.S. data-job salaries in context. Starting with a hypothetical $95,000 Data Analyst offer in Pittsburgh, the story shows which companies file H-1B applications for data roles, how salaries vary by metro and job title, and how readers can check their own offers against similar filings. I used 16,570 certified, full-time FY2026 LCA filings and 2024 BEA Regional Price Parities.

## Changes made since Part II

In Part II, I developed the storyboard, draft charts, and a plan for user research. The final version keeps the same six-part structure but makes the story more useful for someone considering a real job offer. The biggest addition is **Check Your Offer**, a Tableau tool where readers select a metro area, a job role, and their offered salary, then compare it with matching H-1B salary filings. I also show the matching sample size so readers know when the comparison is based on relatively few records.

Based on feedback, I made the ending more actionable. I included links to reliable sources for further research and reminded readers to consider housing, commuting, taxes, benefits, and work-life balance before deciding. I also made data limitations clearer: H-1B filings are not confirmed hires; offered base pay does not include stock, bonus, or benefits; and the comparisons do not control for experience.

## The audience

I designed the story mainly for international CMU graduate students looking for Data Analyst or Data Scientist positions in the United States. Some readers want to know which employers file applications for these jobs. Others want to compare cities or evaluate an offer they have already received. Those needs shaped the sequence from employers, to location, to role, and finally to the individual salary checker.

I chose Pittsburgh for the opening example because it is familiar to students at CMU. I kept labels and explanations simple so that readers do not need a background in immigration data or statistics to follow the comparisons. The checker also gives context about how many records match a user's choices rather than making the percentile appear more precise than it is.

## Final design decisions

I used Shorthand's scrolling format to guide the audience through one question at a time instead of presenting every chart at once. The employer visualization pairs filing counts with median salaries to show that more filings do not necessarily mean higher pay. The metro comparison places nominal salaries next to regional price levels. The role chart shows how much job title matters. The interactive checker is the final step, where readers can apply the data to a salary they care about.

I decided to keep the metro graphic static rather than spend more time building a second interactive feature. That let me focus on making the salary checker understandable and useful. I also used direct captions and caveats to distinguish salary **filings** from confirmed employment outcomes. An offer higher than a share of matching filings does not necessarily mean it is higher than that share of all real-world job offers.

## What I learned

The most important lesson was that a salary figure is not meaningful without a comparison group. A $95,000 offer can look different depending on the role, metro area, sample size, and local costs. I also learned that the design work continues after the analysis: the denominator, source limitations, and final call to action matter as much as a visually appealing chart.

Feedback helped me move from a set of salary comparisons toward a decision-support story. With more time, I would explore more detailed living costs and the parts of compensation not recorded in LCA filings, but I did not want to suggest the current dataset could answer questions it cannot.

## References and materials

- [Published Shorthand story and its detailed sources](https://carnegiemellon.shorthandstories.com/is-your-data-job-offer-a-good-one/index.html)
- [Part I: initial concept, data sources, and sketches](https://imsh4ron.github.io/dataviz-portfolio/final-project-part-one)
- [Part II: storyboard, draft visualizations, and user research](https://imsh4ron.github.io/dataviz-portfolio/final-project-part-two)
- [U.S. Department of Labor: OFLC disclosure data](https://www.dol.gov/agencies/eta/foreign-labor/performance)
- [U.S. Bureau of Economic Analysis: Regional Price Parities](https://www.bea.gov/data/prices-inflation/regional-price-parities-state-and-metro-area)
- [U.S. Bureau of Labor Statistics: Occupational Employment and Wage Statistics](https://www.bls.gov/oes/)

## AI acknowledgement

I chose the topic and story, checked the data, built the Tableau visualizations and salary checker, and conducted the research for this project. Claude (Anthropic) helped with data-cleaning scripts, the draft metro chart, implementation guidance for Tableau, and text/layout drafts for Shorthand. ChatGPT (OpenAI) helped review the final submission requirements and draft this Part III reflection. I reviewed the content and am responsible for its accuracy, citations, and final design.

## Final thoughts

My goal was to make a data story another student could actually use. I am pleased that the final work goes beyond reporting median salaries: it helps readers compare their own offers and understand the limits of the data. **The most important takeaway is to use salary data to start a better decision, not to treat one number as the whole answer.**


[← Back to portfolio home](https://imsh4ron.github.io/dataviz-portfolio/)
