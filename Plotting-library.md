How should we generate the plots?
* One idea is to generate SVG or PNG plots in Python (using jaratoolbox), save them to disk and load them on request.
* Another idea is to use a javascript plotting library (such as D3.js) to render them directly on the webpage. See a list http://www.sitepoint.com/15-best-javascript-charting-libraries/
* Last, there are tools that allow generating the plots online and linking to them. See for example the [issue about Plotly](/sjara/jaraviewer/issues/2).