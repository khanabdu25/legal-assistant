# legal-assistant

CHANGELOG:

DEC 30th, 2026:
- Realized markdown is better for the future ingestion running doc as it preserves the styling and formatting making for better readability and maintainability.
- Have made a mental note (as well as literal, here) to go back and make sure that the benefitting unit ids list under each source is up to date - by following all the mentions of that specific document id in the repo.

DEC 23rd, 2026:
- Found it important to paste the cross references which the AI suggests so that I can make sure that that specific reference is what it intended - this is because context could be full and the AI may have forgotten.

DEC 22nd, 2026:
- Found it helpful to keep a running future ingestion doc which lists all the sources that would be beneficial to ingest in the future, along with what units would benefit from the addition(s).
- This avoids me having to scan the entire corpus again unit by unit in order to generate such a list.

DEC 10th, 2026:
- Found a major error that the AI made during unit generation for one of the documents which is that it made all the parent unit id's the same, losing the hierarchy of the document completely. For example subsection 3d did not reference subsection 3 (local parent) but rather the document as a whole.
- I suspect it did this for efficiency reasons while generating a lot of units. I am glad I caught this.
- This checking came as an extension of the footnote linking check that I embarked on earlier.

DEC 5th, 2026:
- Got the idea of maintaining a "failure patterns" doc (simple text file) that stores all the possible failure points given this document's unique chunking structure (as it varies for document). This ensures that testing is easier as you don't have to do a massive rescan again at the time of testing to refamiliarize yourself with the content and style of the document.
- Starting to take footnote linking seriously - in the metadata of the footnote unit object, listing all of the units in which it is referenced.

NOV 28th, 2026:
- Designed the first Postgres entity which is retrieval unit. It is shape of how individual retrieval units are to be stored. This normalization process is important for structured data retrieval. As Im generating units I'm thinking critically about what data needs to stay together for sufficient context and what data can be separated to improve retrieval efficiency.

NOV 22nd, 2026:
- Completed a substantial milestone: initial corpus now contains nine processed sources across three different types of legal information: primary, judicial, and explanatory

NOV 21st, 2026:
- It just occured to me that although I am in the processing stage and chunking into all these neat little subsections for a very structured ingestion, I am not really relating them together such that those relationships can be followed for the more specific questions that need exact references from the source material.

NOV 20th, 2026:
- Started on ingesting "A Practical Guide for Tenants & Landlords." It's a way newer PDF with a very clear font, which is what has resulted in zero problems in the ingestion thus far which I am thankful for. 
- The logical partition points for this document are the sections outlined in the TOC, with each section further being broken down into question and answer pairs.

NOV 19th, 2026:
- Upon finishing the processing of the initial 3 primary sources in the corpus, I started on the processing of the judicial sources next. Still making sure to preserve important metadata and chunk stategically in the json to prepare for the database chunking

NOV 16th, 2026:
- Was careful not to put words that are misspelled but could be a valid word in another context in the misspelled json as that would silently correct things that are valid in another context.

NOV 11th, 2026:
- Found that some misspelled words were being repeated over and over again so made a json collecting all of them and wrote a Python script to find and replace the misspellings in the raw extracted txt file based on the json.

NOV 8th, 2026:
- Hit my first parsing hurdle which is processing super long documents especially PDFs. Initially wanted to take pictures of pages one by one and feed it to AI to extract the text but realised that was super inefficient.
- Instead started using poppler-utils pdftotext command line tool, getting a few pages at a time.
- Learned that OCR can sometimes mess up, especially at the edges of pages or with italicized words. I am going in and fixing wrong spellings and being really explicit with the AI which is chunking the output of the pdf parse to not silently guess the fixes for errors but to instead bring it up to me.
- One PDF in particular since it is an amendment has the issue of strikethroughs which my command line tool does not catch. I have to go in and manually see what the condensed passage is with strikethroughs considered.

NOV 7th, 2026:
- Got started on initial stage of processing - preserving text verbatim, but getting it into a much more
structured format. Capturing every piece of metadata possible so the AI doesn't have to lookup context and category details every time.
- Each json has a list of sections. This makes it far easier to populate the databases for my goal of chunking which will be a later step.  

NOV 5th, 2026:
- Earlier was using the Chrome sources tab to try to get the full html, which worked out fine for simpler pages but for other ones it either didn't work or the html had massive noise with elements like navbars, ad images, footers with social media links, css etc cluttering the corpus. 
- Figured out how to get it from elements tab instead, by finding the main container div which contains the meat of the webpage, and expanded that recursively before copying (copy outer html). This turned out to be a much better and reliable approach.

NOV 4th, 2026:
- Started the project. Learned a lot about what RAG actually is, why a mix of structured and vector databases for a legal RAG-based assistant, the various "engines" needed for a project like this, what niche of law I want to focus on.
