# PowerPoint conversion options
## LibreOffice or variations
### Pros
- Simple to setup
- Plenty of example of how to run it as a server in a docker contaienr

### Cons
- Not very accurate
- Data loses is proportionally related to complexity of presentations
- Chart and bullet point alignments are lost


## MS Office 365
### Pros
- Works perfect
- Can output to PNG files

### Cons
- More complex setup
- Standalone office needs a special Microsoft 365 Unattended License
- Will need a custom python wrapper to turn it into a service that can run in docker
- Requires X86 windows based runners

## MS Power Automate
### Pros
- Works perfect
- GUI based scripting

### Cons
- Only outputs to PDF
- Must purchase a process license
- Requires account and bot setup
- Requires coding/configuration to create a Rest/RPC wrapper

<br/><br/>

# PDF Splitting Options
## Use Native Linux Tool e.g. pdftoppm
### Pros
- Works perfect
- Quick turnaround
- works on all platforms

### Cons
- Reliant on 3rd party tool

## Use puppeteer or node canvas
### Pros
- Works perfect
- Lots of examples
- Quick turnaround

### Cons
- Reliant on 3rd party dependencies

## Write code from scratch
###  Pros
- Complete control of code
- No reliance on 3rd parties

### Cons
- Complex code
- Will have to write a PDF viewer and a screen shot tool
- Will take a lot longer
