# daml-assignment2

**1. Permission**
For this assignment, I collected press releases from GOV.UK. Before scraping the website, I checked its robots.txt file and terms of use to determine whether automated data collection and reuse were permitted. 

The relevant lines from the robots.txt file are:
    User-agent: *
    Disallow: /*/print$
    # Don't allow indexing of site search
    Disallow: /search/all*
    Sitemap: https://www.gov.uk/sitemap.xml

Furthermore, the Open Government Licence states that users are free to:
- copy, publish, distribute, and transmit the information
- adapt the information

The license requires users to acknowledge the original source, and provide a link to the license. Therefore, the collection and reuse of information covered by this license are permitted, provided that these conditions are respected.

Contains public sector information licensed under the Open Government License (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/1/open-government-licence.htm).

**2. Scraping**
For this assignment, I collected 50 URLs of GOV.UK press releases related to child and family social work. These URLs were collected manually and stored in a Python list in scrape.ipynb. I checked that all URLs were unique and that none overlapped with the Urls used in the pilot round.

The web pages were downloaded using requests, and BeautifulSoup was used to extract the first full paragraph of each press release. A waiting time of one second was included between requests. The texts were cleaned by removing HTML tags, unnecessary whitespace and line breaks. 

The resulting dataset was saved as data.csv, containing four columns: id, url, date_scraped and text. 

Some encoding issues were identified in the text, particularly involving special characters such as pound signs and apostrophes. These issues affect the presentation of some texts but generally do not prevent their interpretation of annotation. 

**3. Annotation task**
The goal of the annotation task is to identify the main focus od UK government press released related to child and family social work. The unit of annotation is the first full paragraph of each press release, excluding titles, subtitles, and bullet point.

Each text receives exactly one of the following labels:
- healthcare
- family_support
- employment_financial_support
- safeguarding_regulation
- other

This annotation task is interesting because it provides insight into the different social issues and policy areas that the UK government focuses on in its public communication. Furthermore, government press releases often address multiple policy areas simultaneously, making the identification of their primary focus an interesting annotation task.

**4. Pilot round**
During the pilot round, my classmate and I independently annotated 20 texts using the first version of the annotation guidelines (guidelines_v1).

We agreed on 11 out of 20 texts, resulting in a percentage agreement of 55% and a Cohen's kappa of approximately 0.416. This indicates moderate agreement and suggests that the initial guidelines left room for different interpretations.

The main disagreements resulted from overlapping categories, particularly when texts combined family support, financial assistance, healthcare, and safeguarding measures. For example, a press release about Tax-free childcare was interpreted by me as financial support, and my classmate interpreted as family support. 

Based on these disagreements, I revised the annotation guidelines (guidelines_v2). The five original labels were retained, but their definitions were expanded and more specific decision rules were introduced. The revised guidelines distinguish between the primary policy objective, the intended beneficiaries and the means through which the objective is achieved. Additionally, the use of the other category was clarified.

**5. Main round**
For the main annotation round, I selected 20 texts from the scraped dataset and annotated them using guidelines_v2. The revised guidelines provided more specific instructions for distinguishing between overlapping categories. 

For example, article)20 concerns financial recruitment incentives for graduate teachers in nurseries. Although the text discusses employment and financial incentives, these can be interpreted as a means of improving early childhood services rather than as the primary policy objective. The revised guidelines therefore support the use of family_support rather than employment_financial_support.

**6. Collaboration and use of AI**
I collaborated with Jeltje Sikma. 

I used AI to help explain errors I encountered that I could not fix myself.

