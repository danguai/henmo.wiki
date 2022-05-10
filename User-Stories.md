# User Stories

## Sign Up
* As an unregistered and unauthorized user, I'm able to sign up for the website via a sign-up form.
  * On the /signup page:
    * I can enter my username, first name, last name, email and password on a form.
    * I'll be logged in upon successful completion of the form and redirected to the home page.
  * When I enter invalid data on the signup form:
    * I'll see validators showing me what is missing or wrong.

## Log in
* As a registered and unauthorized user, I'm able to log in to the website via a log-in form.
  * On the /login page:
    * I enter my username and password on a form.
    * I'll be logged in upon successful completion of the form and redirected to the home page.
  * When I enter invalid data on the login form:
    * I'll see validators showing me there’s an error in the submission.

## Log Out
* As a logged in user, I can log out with a button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.

## Outgoing Payments - PAY
### Create Outgoing Payment
- As an authorized user ( logged in ) I can create a new payment.
  * I have access to a form to create a new payment.
  * I can choose the amount to pay, and a small description of what the payment is about.
  * Upon form submission, I'm redirected to the confirmation page where I can update the request or cancel it.
    * After confirmation page, I’m redirected to home page.
### Read Outgoing Payments
- As an authorized user ( logged in ) I can read all my transactions on the home page.
  * On my list of transactions, the difference between incoming and outgoing is obvious
    * Each transaction has a confirmation button.
### Read Outgoing Payment
- As an authorized user ( logged in ) I can click on any payment on my home page, a modal is open showing information about the payment, with a confirmation button.
### Updating Outgoing Payment
- As an authorized user ( logged in ) I can update a payment made by me, in the confirmation modal.
  * I can click out of the modal and I can see my home page, with all transaction on it.
  * If I click on the confirmation button of an outgoing payment the payment is not editable anymore.
### Delete (CANCEL) Outgoing Payment
- I can delete any payment that I have created.
  * If I click delete, a confirmation modal pops up.
    - clicking the yes button will delete the payment
    - clicking the no button will cancel the operation

## Incoming Payments - REQUEST
### Create Incoming Payment
- As an authorized user ( logged in ) I can create a new payment request.
  * I have access to a form to create a new payment request.
  * I can choose the amount to get pay, and a small description of what the requested payment is about.
  * Upon form submission, I'm redirected to the confirmation page where I can update the request or cancel it.
    * After confirmation page, I’m redirected to home page.
### Read Incoming Payments
- As an authorized user ( logged in ) I can read all my transactions on the home page.
  * On my list of transactions, the difference between incoming and outgoing is obvious
    * Each transaction has a confirmation button.
### Read Incoming Payment
- As an authorized user ( logged in ) I can click on any payment on my home page, a modal is open showing information about the payment, with a confirmation button.
### Updating Incoming Payment
- As an authorized user ( logged in ) I can update a payment request made by me, in the confirmation modal.
  * I can click out of the modal and I can see my home page, with all transaction on it.
  * If I click on the confirmation button the requested payment the creator of the request can’t edit it.
### Delete (CANCEL) Incoming Payment
- I can delete any requested payment that I have created.
  * If I click delete, a confirmation modal pops up.
    - clicking the yes button will delete the payment
    - clicking the no button will cancel the operation

## Funds
### Create Funds
- N/A
### Read Funds
- I can read the total funds in my account.
### Update Funds
- I can update total funds in my account. It can’t never go bellow 0.
  * If I try to do a transaction higher than the funds in the account, it will be rejected.
### Delete Funds
- N/A

## Friends
### Create Friend
- I can add users to my list of friends
### Read Friends
- I can see a list of all my friends.
### Update Friend
- N/A
### Delete Friend
- I can unfriend a friend.
