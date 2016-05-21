# Latex: A Quick Start

This is a tutorial to show you how to write a paper using latex. Download an example [here](latex_example.tar.gz)
This tutorial is mainly for my students to quickly learn how to use latex to write a conference paper in Computer Science, and help to avoid common mistakes. Some of the tips may not be generally applied in other contexts. A more detailed Latex tutorial can be found [here](https://en.wikibooks.org/wiki/LaTeX/Tables) and [here](http://tex.stackexchange.com/).

### How to use it
Compile the paper to create a PDF file

    make

Clean temporary files and re-generate the PDF
    
    make clean; make

### Basic Tips
* Edit the main text of the paper in *.tex files. 
* Use one tex file for each section in the paper, which makes it easier for multiple people to edit together
* Edit the references in the *.bib files. For each entry, only keep the author, conference, title and year.  
* We use svn or github for version control. Do not check in any temporary files (*.dvi *.aux *.ps *~ *.log *.lot *.lof *.toc *.blg *.bbl *.pdf) because they will always create conflicts.
* Always try to use eps figures, never use png or jpg
* For submission version, do not include the copyright box or acknowledgement section. 
 
### Common Questions


#### My paper goes over the page limit, how to save some space?
Here are some latex tricks to save some space. But the first thing you should try is to make your writing more concise and clear. 
* use "\small" for your table and bibgraphy.
* add "\vspace{-0.1in}" between the figure and its caption
* add "\vspace{-0.05in}" between section title and the text below. 
* use "\para" to replace "\subsubsection" or some "\subsection". 
* put 3 figures in a row 

#### How to organize figures and subfigures?
Put 1 figure on a single column 
Put 3 figures in a row across two columns
Use subfigures to share the same caption

#### How create some common tables?
A basic table
A more sophisticated tables




 
   




