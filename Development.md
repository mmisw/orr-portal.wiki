@veer11997 Thanks your interest!

This wiki is initially based on the current [development.md](https://github.com/mmisw/orr-portal/blob/master/development.md) file,

In a nutshell, a local development environment can be set up as follows:

Core requirements:  [NodeJs](https://nodejs.org/) and [Gulp](http://gulpjs.com/)

```
git clone https://github.com/mmisw/orr-portal.git
cd orr-portal
npm install
npm install --global gulp-cli
```

Create `src/app/js/local.config.js` with:
        
      appConfig.portal.mainPage       = undefined;
      appConfig.orront.sparqlEndpoint = "http://cor.esipfed.org/sparql";
      appConfig.orront.rest           = "http://cor.esipfed.org/ont";

which will make your local orr-portal get information from the ESIP COR instance of the ORR.

Finally:

```
gulp dev
```

should open http://localhost:9001/src/app/indexdev.html in your browser.

You can then make changes in the code using your favorite IDE or text editor, and reload that page to see the changes.
