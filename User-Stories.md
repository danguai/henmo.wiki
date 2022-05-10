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
- As an authorized user ( logged in ) I can create a new outgoing payment.
  * I have access to a form to create a new outgoing payment.
  * I can choose the amount to pay, and a small description of what the payment is about.
  * Upon form submission, I'm redirected to the confirmation page where I can update the request or cancel it.
    * After confirmation page, I’m redirected to home page.
### Read Outgoing Payments
- As an authorized user ( logged in ) I can read all my approved transactions on the home page.
  * If the transaction has been approved, it shows in the home page
  * If the transaction is waiting for approval, it shows in a tab: pending > outgoing.
    * Each transaction has a confirmation button.
    * Each transaction has to be confirmed before moving to home page.
  * On my list of transactions (approved transactions) the difference between incoming and outgoing is obvious    
### Read Outgoing Payment
- As an authorized user ( logged in ) I can click on any payment on my home page, a modal is open showing information about the payment.
- As an authorized user ( logged in ) I can click on any outgoing payment in my pending tab, a modal is open showing information about the payment and a confirmation button.
### Updating Outgoing Payment
- As an authorized user ( logged in ) I can update an outgoing payment in the pending tab before being approved by the receiver.
- If I click on the confirmation button of an incoming payment, the payment will not be editable anymore by their owner.
### Delete Outgoing Payment
- I can delete any outgoing payment in the pending tab before being approved by the receiver.
  * If I click delete, a confirmation modal pops up.
    - clicking the yes button will delete the payment
    - clicking the no button will cancel the operation

## Incoming Payments - REQUEST
### Create Incoming Payment
- As an authorized user ( logged in ) I can create a new incoming payment.
  * I have access to a form to create a new incoming payment.
  * I can choose the amount to pay, and a small description of what the payment is about.
  * Upon form submission, I'm redirected to the confirmation page where I can update the request or cancel it.
    * After confirmation page, I’m redirected to home page.
### Read Incoming Payments
- As an authorized user ( logged in ) I can read all my approved transactions on the home page.
  * If the transaction has been approved, it shows in the home page
  * If the transaction is waiting for approval, it shows in a tab: pending > incoming.
    * Each transaction has a confirmation button.
    * Each transaction has to be confirmed before moving to home page.
  * On my list of transactions (approved transactions) the difference between incoming and outgoing is obvious    
### Read Incoming Payment
- As an authorized user ( logged in ) I can click on any payment on my home page, a modal is open showing information about the payment.
- As an authorized user ( logged in ) I can click on any incoming payment in my pending tab, a modal is open showing information about the payment and a confirmation button.
### Updating Incoming Payment
- As an authorized user ( logged in ) I can update an incoming payment in the pending tab before being approved by the payer.
- If I click on the confirmation button of an incoming payment, the payment will not be editable anymore.
### Delete Incoming Payment
- I can delete any incoming payment in the pending tab before being approved by the payer.
  * If I click delete, a confirmation modal pops up.
    - clicking the yes button will delete the payment
    - clicking the no button will cancel the operation


## Funds
### Create Funds
- N/A
### Read Funds
- I can read the total funds in my account.
  * Funds always start at 0
### Update Funds
- I can update total funds in my account. It can’t never go bellow 0.
  * If I try to do a transaction higher than the funds in the account, it will be rejected.
### Delete Funds
- N/A

## Friends
### Create Friends
- I can add users to mty list of friends
### Read Funds
- I can see a list of all my friends.
### Update Funds
- N/A
### Delete Funds
- I can unfriend a friend.
