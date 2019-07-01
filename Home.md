# Home
Aloha, and welcome to the xpense wiki page! Xpense is a expense tracker web app made by Team E<sup>2</sup>. Xpense allows you to easily record your expenses and sort them into different accounts. Users will be able to enter a preexisting sum of money they already have and log the withdrawals and deposits conducted. Our web app does not use any of your actual bank or card information, so users do not have to worry about entering any sensitive personal information.

# Table of Contents
* [Contact Us](#contact-us)
* [User Guide](#user-guide)
    * [Registration](#registration)
    * [Creating your first account](#creating-your-first-account)
    * [Overview](#overview)
    * [Account overview](#account-overview)
        * [Depositing/withdrawing money](#depositingwithdrawing-money)
    * [Security Notes & Disclaimers](#security-notes--disclaimers)
    * [Copyright](#copyright)

# Contact Us
Team E<sup>2</sup> consists of members Emily Pang and Ethan Chow. 
Contact information can be given upon request.

# User Guide
## Registration
The first thing to do when using our app is to make an account! Even though xpense does not use any of your bank information, it's still good to protect your spending information, as well as the information of any amount of money you claim to own. We do this by making every user sign in with an email and a password. To get started, click on the 'SIGN UP' button on the home screen in the top right corner to get taken to our registration page.

![The registration page](https://github.com/eppang/xpense/blob/master/doc/image/registration.PNG?raw=true "The registration page")

On the registration home page, enter in your email and create a password. Each password must have:

- At least 8 characters
- At least 1 number
- At least 1 lowercase letter
- At least 1 uppercase letter
- A symbol (e.g. !@#$%^&*)
- Cannot be the same as your email

After doing this, click on the 'REGISTER' button. 

A page will pop up saying that you were sent a verification email to the email address you have provided. At this point, check your email and click on the verification link provided.

![The verification page](https://github.com/eppang/xpense/blob/master/doc/image/verification.PNG?raw=true "The verification page")

When you click on the link in your email, it will take you to a 401 error page, like the one pictured below. Don't worry - this is normal!

![The error page](https://github.com/eppang/xpense/blob/master/doc/image/error.PNG?raw=true "The error page")

This means that your account is verified, and you can click on the 'Try logging in' link at the bottom of the page. This will take you back to the home page, where you can log into your account.

![The sign-in page](https://github.com/eppang/xpense/blob/master/doc/image/signin.png?raw=true "The sign-in page")

Once you log in, you will be redirected to Okta, a trusted company that we use to manage user authentication. 

![The okta page](https://github.com/eppang/xpense/blob/master/doc/image/okta.PNG?raw=true "The okta page")

From here, you will choose a security question and provide the correct answer to the question. After that, choose a photo you like from the provided photos. This process ensures your account's security in case anyone tries to reset your password. Be sure to take note of the information you provided and store it somewhere you trust, in case you ever need to use it. After you are finished, click on 'Create My Account'.

## Overview

![The overview page](https://github.com/eppang/xpense/blob/master/doc/image/overview.png?raw=true "The overview page")

The overview page is essentially the user home page of the app. It displays all of your accounts along with their current balances. You can click on any of the account names to view a more detailed overview of the account, as well as to log any transactions within that account. At any time, you can return to this page by clicking the xpense logo in the top left corner.

Additionally, you can click on the button with the plus sign on the right-hand side to add another account.

## Creating your first account

![The account creation page](https://github.com/eppang/xpense/blob/master/doc/image/account-setup.png?raw=true "The account creation page")

Now, we're finally ready to start keeping track of our spending. Enter in the name of the account you will be keeping track of (e.g. savings, checking, wallet...). Then, enter the amount of money that is currently associated with that account. Once all this information is entered, you can go ahead and hit the 'FINISH' button! Of course, if you would like to create another account, you can click the 'ADD ANOTHER ACCOUNT' button and repeat this process.

## Account Overview

![The account overview page](https://github.com/eppang/xpense/blob/master/doc/image/account-overview.PNG?raw=true "The account overview page")

You can view individual account information by clicking on the name of the account in the user home page. In the account overview, you can view all the transactions made to the account you're focusing on. Each transaction displays a title pertaining to what the transaction was for, the date it was created, and how much money was deposited or withdrawn from the account.

### Depositing/withdrawing money

In the upper right corner, there is a plus dropdown button that will allow you to add a deposit or withdrawal transaction. Upon clicking one of the options, a pop-up window will appear.

![The account transaction page](https://github.com/eppang/xpense/blob/master/doc/image/transaction.PNG?raw=true "The account transaction page")

In this window, you can input what the transaction is for, the date, as well as how much money you want to withdraw or deposit. Once you are finished, you can hit the 'FINISH' button. After you confirm the transaction, it will appear at the top of the list of transactions in the account overview, and the overall account total at the top of the overview will change to reflect the amount of money you have deposited or withdrawn.

## Security Notes & Disclaimers

The user authentication services are handled by Okta, Inc., and any user vulnerabilities or complications associated with authentication are not the responsibility of Team E<sup>2</sup>.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Copyright
Copyright 2019 Team E<sup>2</sup>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.



