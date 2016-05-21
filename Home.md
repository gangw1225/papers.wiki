# Latex: A Quick Start

This is a tutorial to show you how to write a paper using latex. Download an example [here](latex_example.tar.gz)
This tutorial is mainly for my students to quickly learn how to use latex to write a conference paper in Computer Science, and help to avoid common mistakes. Some of the tips may not be generally applied in other contexts. 

### How to use it
Compile the paper to create a PDF file
    make

Clean temporary files and re-generate the PDF
    make clean; make

Basic tips
* * * Edit the main text of the paper is in *.tex files. We usually use one tex file for each section in the paper. This makes it easy for multiple people to edit the paper together and avoid conflicts in version control (e.g., github, svn)
* * * We often use svn or github for version control. Please only check in the tex, bib, figures and style files. Do not check in any temporary files (e.g., *.dvi *.aux *.ps *~ *.log *.lot *.lof *.toc *.blg *.bbl *.pdf) because they will always create conflicts no matter which section you edit. 
* * * Edit the references in the *.bib files. For each entry, only keep the author list, conference name, paper title and year of publication.  








