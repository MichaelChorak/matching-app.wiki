> _Topic #3 - Minify assets that get send to the client_  
> _Set-up a small build chain that minifies code that get sends to the client._   
> _For example you can use UglifyJS or CSSNano to minify JavaScript or CSS._ - Sofya

### **What is Minification?**  
Minification is a way in which code and formatting in web pages and script files are minimized (reducing size).   
It is a method used to reduce loading time.  
Minification drastically improves the speed of the website and its accessibility,  
which links directly to a better user experience.

### **Why is Minification useful?**  
When coding you use a lot of whitespaces, comments or code to make it clear for yourself but also for someone else who reads your code. The browser does not need these points to understand the code, so for the client-side they are irrelevant. They can only cause additional network traffic without providing any functional benefit to the output.


***


### **UglifyJS**  
The UglifyJS module allows us to minimize .js files and retrieve this minimization in another file. This way we keep the original code as it was and the new files can be used when we put the website live.

- How to use uglylifyJs module in nodejs?
```
//get a reference to the uglify-js module
var UglifyJS = require('uglify-js');
 
//get a reference to the minified version of file-1.js
var result = UglifyJS.minify("file-1.js");
 
//view the output
console.log(result.code);
```  
In the example above, the second line reads:  
`var result = UglifyJS.minify("file-1.js");`  
`file-1.js` is minified here.
The only thing missing is code that puts the minified version into a new file, so we have both versions in our possession.

***


### **cssNano** 
Cssnano is a minifier that allows us to specifically minimize .css files, cssnano is used together with PostCSS package where you can transform files easily and quickly, in this case a compact size.

install cssnano --save-dev`.  
install postcss-cli --global`.    
Next, we are going to configure cssnano by creating a `postcss.config.js` file and putting all the plugins used in your project in it:
```
module.exports = {
    plugins: [
        require('cssnano')({
            preset: 'default',
        }),
    ],
};
```
`postcss input.css > output.css`  
This is done in the command line, so a new file is created from the input.css file output.css which contains the minified css.



_Sources_  
[Minification](https://www.imperva.com/learn/performance/minification/)  
[UglifyJs with node](https://blog.kevinchisholm.com/javascript/node-js/getting-started-with-the-uglify-js-node-js-module/)  
[cssnano](https://cssnano.co/docs/Introduction/)  
[postcss](https://www.toptal.com/front-end/postcss-sass-new-play-date)


