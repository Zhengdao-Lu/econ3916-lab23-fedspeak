# econ3916-lab23-fedspeak
Reading the Fed: FOMC Minutes as Data
Objective
I analyzed Federal Open Market Committee (FOMC) minutes to see how the Fed's language changed over time and which words stood out at individual meetings.

Methodology
- I loaded the minutes from 243 meetings held from February 2, 2000, to July 29, 2026.
- I converted the text to lowercase, removed numbers, punctuation and stop words, and reduced the remaining words to their dictionary forms.
- I built a TF-IDF matrix with 243 documents and 5,000 terms and wrote tfidf_score() to calculate individual word scores using the textbook formula.
- I measured net sentiment and uncertainty using short word lists based on the Loughran-McDonald dictionary.
- I plotted both scores over time and marked four major economic events to see how the Fed's language changed around them.
- I compared sentiment and uncertainty before and after March 2020 using averages and box plots.
- 
Key Findings
The terms with the highest average TF-IDF scores were "messrs," "july," and "loan." I found that meeting dates and attendance lists influenced some of the results. In the March 15, 2020 meeting, "coronavirus" had a TF-IDF score of 0.01852, the highest among the four words I compared.

Average net sentiment was 0.007020. The most negative meeting occurred on December 16, 2008, with a score of -0.0192. I noticed that sentiment dropped sharply during the financial crisis, while uncertainty reached its highest point earlier, on June 28, 2007.

After March 2020, average net sentiment fell from 0.008107 to 0.003127. The minutes became less positive overall, although average sentiment remained above zero. Uncertainty also decreased slightly from 0.021894 to 0.021087.
