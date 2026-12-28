# CBSE Previous Year Question Papers

**301 CBSE question papers for Class 10 and 12, sorted and free.** Pick your class, pick your subject, and open the paper. No login.

**[Find your paper](https://bhavishyasingla1.github.io/CBSE-Old-Papers/)**

![Choosing a Class 10 subject](docs/screenshots/subjects.jpg)

## How to use

1. Choose Class 10 (123 papers, 7 subjects) or Class 12 (178 papers, 12 subjects).
2. Choose your subject.
3. Filter by year, exam or set and open the PDF.
4. See which topics come up often, and copy a ready-made prompt to study with any AI chatbot.

## Subjects

- **Class 10:** Artificial Intelligence, Computer Applications, Data Science, Electronics and Hardware, English Communicative, English (Language and Literature), Information Technology
- **Class 12:** includes Artificial Intelligence, Computer Science, Data Science, Electrical Technology, Electronics Technology, English (Core), English (Elective), Information Technology, Shorthand, Typography and Web Applications

## How the papers are sorted

Every PDF sits in a folder by class, subject, year, exam and set:

```
Class 10/English Communicative/2024/Supplementary Examination/Set 4/
```

The first collection had 357 files. 56 exact copies were removed. The lists are in `file_mapping.csv` and `duplicate_deletion_log.csv`.

## Run it on your computer

The repo is large because it holds the PDFs. You need [Node.js](https://nodejs.org/) 18 or newer.

```bash
git clone --depth 1 https://github.com/bhavishyasingla1/CBSE-Old-Papers.git
cd CBSE-Old-Papers
npm install
npm start
```

Open `http://localhost:3000`.

| Path | What it is |
|---|---|
| `index.html`, `js/`, `css/` | The website |
| `data/dataset.json` | List of papers and topic trends |
| `scripts/` | Python scripts that read the PDFs and build the list |

## Check a paper or update the index

For a misplaced paper, include the class, subject, year, exam, set and current PDF path in the issue. Compare the paper's first page with the filter labels. Two papers with the same subject and year can still be different sets.

For maintainers, [the index builder](scripts/build_database.py) uses Python 3 and PyMuPDF (`fitz`). Run `npm run build:db` from the repository root only when rebuilding the data. It writes `data/cbse_study.db` and `data/dataset.json`. Review the resulting changes, then use `npm start` to check a changed paper and an unchanged one through the filters. The current `npm test` script is a placeholder.

## Good to know

The question papers belong to CBSE and are shared here for study. For official copies and marking schemes, see [cbse.gov.in](https://www.cbse.gov.in/). Found a paper in the wrong place? Please open an issue.

---

Made by [Bhavishya Singla](https://bhavishyasingla.com). I build things with AI and show you how. [GitHub](https://github.com/bhavishyasingla1) · [LinkedIn](https://www.linkedin.com/in/bhavishyasingla1/)
