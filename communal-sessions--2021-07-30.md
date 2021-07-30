# Experiences with pygetpapers

Existing dir 
````
/Users/pm286/projects/gwas/parkinsons 
````
with some XML and PDF (which may have been corrupt (text messages)

## restart

This is meant to ensure 100 papers with PDF
````
pygetpapers  --restart parkinsons/eupmc_results.json -k 100 -p 
````
gives:
````
tree parkinsons/ | more
parkinsons/
├── PMC3458279
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
├── PMC4321633
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   ├── fulltext.pdf.txt
│   └── fulltext.xml
├── PMC4515295
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
├── PMC4630076
│   ├── eupmc_result.json
│   └── fulltext.xml
├── PMC4722694
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
├── PMC4752982
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
├── PMC4772657
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
├── PMC4838276
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
├── PMC4853162
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml

....

tree parkinsons/ | tail
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
├── PMC8221021
│   ├── eupmc_result.json
│   ├── fulltext.pdf
│   └── fulltext.xml
└── eupmc_results.json

````

## convert PDF to text

(examples in `/Users/pm286/workspace/pyami/pyami/examples/examples.txt)`

adapt to (currently have to have full local filenames)
TODO
/Users/pm286/workspace/pyami/pyami/examples/examples.txt
````
        python /Users/pm286/workspace/pyami/pyami/pyami.py \
             --proj /Users/pm286/projects/gwas/parkinsons \
             --glob   '/Users/pm286/projects/gwas/parkinsons/*/fulltext.pdf' \
             --apply   pdf2txt \
             --outfile   fulltext.pd.txt 
````


