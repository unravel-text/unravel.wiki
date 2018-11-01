Steps are the phases for processing documents. 

There are four steps, each of which adds information to an object that is passed from one to the next.

These steps are the processing that can be done via `celery` or the command line.

Each step can have a number of implementations.

### Source

Get the raw data for a document. 

- This step can be asynchronous. 
- The data could come from a url, a file path, or sting content.

### Parser

Extract / apply structure to a raw document.

- This step can be asynchronous.

### Interpreter

Obtain information from a document.

### Analyser

Summarise or evaluate one or more documents to obtain a summary, statistics, trends, or commonalties.


## Step input and output

Each step takes the same object as input and output. 

See the [Document](document) page for details.