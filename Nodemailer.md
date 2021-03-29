# Send emails with Nodemailer!

__Nodemailer__ is a module for Node applications which makes sending emails easy.

The features of Nodemailer

 - [x] A single module with zero dependencies 
 - [x] Use HTML content, as well as plain text alternative
 - [x] Add Attachments to messages
 - [x] Embedded image attachments for HTML content
 - [x] ES6 code

## How to use Nodemailer?

First you have to install the package through the npm. 

`npm install nodemailer`

Once installed you have to include the dependency into your server files.

`const nodemailer = require('nodemailer');`

when the package is added, you can start using Nodemailer

First, we have to create a transporter which regulates the request.

```javascript
  let transporter = nodemailer.createTransport({
    service: 'gmail',
    auth: {
      user: process.env.EMAIL,
      pass: process.env.EMAIL_PASS
    }
  });
````



You have to choose a service provider which in this case is 'gmail'.
We have to authenticate an account which the emails will be send from, the data is stored in a dotenv file in this case.

After that we have to setup the Nodemailer options:

```javascript
let mailOptions = {
    from: process.env.EMAIL,
    to: req.body.email,
    subject: req.body.subject,
    text: req.body.message
  }
```

Pretty straightforward, choose the sender and then with bodyParser we obtain the data from the form and implent it in the mailoptions.
Once we filled the form, pressed submit then a checks rollout to check if the email has been succesfully send.

```javascript
  transporter.sendMail(mailOptions, (err, data) => {
    if(err) {
      console.log('Error occured');
    } else {
      console.log('email sent!');
    }
  });
  res.render('contact', {
    title: 'Email succesfully send'
  });
});
```

We make use of the 'sendMail' functions and add parameters to ths function. 
When a (err) occurs, we let it log in the console, if the mail succeeds, we also let that know in the console. 
Once the email has been send, the user will be redirected to the contact page again. 


### Used sources
* Reinman, A. (z.d.). Nodemailer :: Nodemailer. Nodemailer. Geraadpleegd op 29 maart 2021, van https://nodemailer.com/message
* Reinman, A. (z.d.). Nodemailer :: Nodemailer. Nodemailer. Geraadpleegd op 29 maart 2021, van https://nodemailer.com/about/
* Send email templates with Nodemailer - Nodejs. (2019, 26 februari). [Video]. YouTube. https://www.youtube.com/watch?v=38aE1lSAJZ8
