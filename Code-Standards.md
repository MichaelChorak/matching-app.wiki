## Code standards binnen ons team
Tabs, 3/5
spaces 2/5?

### Javascript

* We are only going to use `const` and `let`;
* Code will always end with `;`;
* Names will always start with a _small letter_, names existing off multiple words will start
with a _small letter_ and end with a _capital letter_;
* We are mainly using `es6` syntax.

### CSS

* We will always put the title off the page on top with /* comments */, after the css code will follow;
* Classes will be used for common used elements.

### EJS

* We will use the directory views for the ejs files;
* The directory partials will be used for the head, header and footer files;
* All remaining files will be in the directory views with a clear title off the page.

### Formatters


### Linter
Rules
     "semi": ["error", "always"],
        "quotes": ["error", "double"],
        "camelcase": ["error", { "properties": "always" }],
        "block-spacing": ["error", "always"],
        "comma-spacing": ["error", { "before": false, "after": true }],
        "no-mixed-spaces-and-tabs": ["error", "smart-tabs"]
    }
