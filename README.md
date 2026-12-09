# HACKATHON
COLLEGE HACKATHON
Twinscan: Duplicate Web Content Detector

Twinscan finds duplicate and near-duplicate articles in a set of HTML files. It runs entirely in the browser as a single static page, with no build step, no server and no dependencies. Files are read locally and never uploaded.

It has three parts:

Detector: extracts article text, normalizes it, scores pairs with two similarity measures, and groups duplicates with the evidence for each match.
Benchmark: compares MinHash with locality-sensitive hashing (LSH) against brute-force pairwise comparison on 5,000+ generated articles, and reports precision, recall and speedup against a ground-truth file.
Method: a short explanation of the pipeline, with an interactive LSH S-curve.
Quick start

No installation is needed.

Download or clone this repository.
Open index.html in a modern browser (Chrome, Edge, Firefox or Safari).
On the Detector tab, click Load sample set, or choose your own .html files.
Host it on GitHub Pages
Push the repository to GitHub.
Go to Settings > Pages.
Under Build and deployment, select Deploy from a branch, choose the main branch and the / (root) folder, then save.
After a minute the site is available at https://<your-username>.github.io/<repository-name>/.
Features
Detector
Extraction: strips scripts, styles, menus, sidebars and footers using a DOM-density heuristic (see below).
Normalization: Unicode normalization, lowercase, punctuation removal and whitespace collapsing.
Exact duplicates: identical normalized text, even if whitespace, case or punctuation differ.
Reordered copies: the same words in a different order are detected and labelled.
Two similarity measures:
Word overlap: Jaccard similarity on distinct words.
Word-pair overlap: Jaccard similarity on adjacent word pairs (word bigrams). It drops when words are reordered.
Configurable near-duplicate rule: a separate threshold for each measure, and a choice of word only, word-pair only, both must pass, or either passes.
Minimum-length rule: articles under a configurable word count only match if they are exact copies, so short articles are not falsely grouped. Other short matches are listed as possible matches.
Transitive grouping: union-find joins matches, so if A matches B and B matches C, all three are in one group.
Evidence: each group shows both scores, shared words, words found in only one article and the normalized text.
Edge cases handled: different whitespace, reordered words, short articles, empty pages.
Benchmark
Generates a synthetic corpus of 5,000+ HTML pages (default 5,000, up to 20,000) with navigation, sidebars and footers, plus a ground-truth file (id,cluster).
Duplicates include formatting-only copies, lightly edited copies (3% of words changed), moderately edited copies (8%) and copies on different simulated sites. Some unrelated articles share an opening paragraph as hard negatives.
Runs brute force (every pair) and MinHash + LSH with the same word shingles, threshold and union-find grouping.
Reports time, pairs compared, precision, recall, F1, number of groups, speedup, and the share of pairs LSH skipped.
Shows the LSH S-curve midpoint, the probability that a pair at the threshold becomes a candidate, and examples of pairs brute force found but LSH missed.
Lets you upload your own ground-truth CSV to re-score the last run.
Options: shingle size, bands, rows per band, Jaccard threshold, boilerplate stripping on or off, and exact verification of LSH candidates on or off.
How it works
Pipeline
Extract the article block from each page.
Normalize the text.
Compare each pair with word overlap and word-pair overlap, and check for exact and reordered copies.
Group matches with union-find.
Boilerplate heuristic: dominant clean-text subtree
Remove scripts, styles and forms.
Score every element by its link-free text length multiplied by (1 − link density).
Starting at the body, move into the child that holds at least 80% of its parent's score. Stop when no child does.
Inside the chosen node, delete any block where more than half of the text is link text.

Menus, related-story lists and footers are made of short link text, while the article is long, contiguous and mostly plain text. The heuristic needs no class names or tag names, which differ on every site. A lower cut-off would descend into a single paragraph and lose the rest of the story. A higher one would stop at a wrapper that still contains the sidebar.

Known weakness: a very short article beside a long plain-text footer can be mistaken for the footer.

MinHash and LSH
Each article becomes a set of hashed word shingles (default 3 words).
A MinHash signature of K = bands × rows values is computed per article. The chance that two signatures agree at one position equals the Jaccard similarity of their shingle sets.
Signatures are split into bands. Two articles become candidates if they agree on every row of at least one band. The chance of that at true similarity s is 1 − (1 − s^r)^b, with its midpoint near (1/b)^(1/r).
Candidates are verified with exact Jaccard similarity before grouping.

Defaults: 128 hash functions, 32 bands of 4 rows, threshold 0.5.

Example benchmark results

The core hashing and scoring code was run in Node.js on the 5,000-article corpus with the article text isolated directly, at a Jaccard threshold of 0.5.

Measure	Brute force	MinHash + LSH
Time	about 19.9 s	about 0.6 s
Pairs compared	12,497,500	1,602
Precision	100%	100%
Recall	97.2%	96.8%
F1	98.6%	98.4%

That is roughly a 33x speedup with a small recall loss. Timings depend on your machine and browser, and the in-browser run also includes boilerplate extraction. Run the Benchmark tab to get your own numbers.

Ground-truth file format

A CSV with one article per line. Articles that share a cluster value are true duplicates.

csv
id,cluster
a00001,17
a00002,203
a00003,17

Here a00001 and a00003 are duplicates of each other. Precision, recall and F1 are computed over pairs inside the final groups, so transitive links count.

Project structure
.
├── index.html   # the whole application (HTML, CSS and JavaScript)
└── README.md
Limitations
The benchmark corpus is synthetic. Real articles have more varied vocabulary, so absolute numbers will differ.
Brute force in a browser is slow for large corpora. The benchmark defaults to 5,000 articles and can take 10 to 40 seconds.
Word-set measures ignore word frequency.
Grouping is transitive, so one wrong link can merge two groups.
The page loads two fonts from Google Fonts. Without a network connection it falls back to Georgia and system fonts.
