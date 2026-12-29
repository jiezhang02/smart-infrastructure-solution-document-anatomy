# What goes into a smart-infrastructure solution document?

An open dataset on the anatomy of engineering solution documents: which kinds of
sections **1,182 smart-infrastructure and public-sector technology project documents**
contain, and how that mix changes by industry. The documents break down into
**13,888 sections**, each published as one article in the free reference library at
**[lalogo.ai](https://lalogo.ai/en/)**.

![What solution documents contain](document-sections.png)

## Files

| File | What it holds |
| --- | --- |
| `sections-overall.csv` | For each of 15 section types: number and share of sections, and number and share of documents that contain at least one. |
| `sections-by-industry.csv` | The same section mix for each of 12 industries. |

## Headline findings

- **Software platform** sections appear in **72.7% of documents** and make up 23.0% of all sections; **system design** follows at 21.0% of sections.
- Only **8.5% of documents** have a section on **budget and benefits**, and **4.6%** one on **standards and compliance**.
- A dedicated **security** section appears in **23.5% of documents**; **operations and maintenance** in 19.5%.
- **Government data** projects give **8.4% of their sections to security**, more than double the 3.9% average, and 19.4% to data.
- The median document splits into **8 sections**; the longest tenth run past 26.

## Method and limits (read before citing)

Source documents are Chinese-market engineering solution documents (design proposals,
master plans, engineering designs, tender specifications), anonymised, rewritten and
translated into English. Each document was split into self-contained sections, and
each section was assigned one of 15 types by automated classification. Near-duplicate
and very thin sections were left out. A document without a dedicated section of some
type may still cover that topic inside another section, so read the shares as
"has a dedicated section", not "mentions the topic".

## License

Data: **CC BY 4.0**. If you use it, please attribute *lalogo.ai* with a link to
<https://lalogo.ai/en/>.
