# Reviewer guide

This guide lets you test PaySplit end to end on the live site in about 20 minutes. You don't need
to install anything or sign up for any sandbox.

## Before you start

| What | Where |
| --- | --- |
| Web app | https://paysplit-web-iota.vercel.app |
| API health check | https://paysplit-api-r858.onrender.com/health (should show `{"status":"ok"}`) |
| Admin login | In the submission form, not in this public repository |

You'll use two accounts:

- **Your own customer account**, which you create in step 1.
- **Demo admin**: sends sandbox test pay-ins and reads the audit log. Its login is in the
  submission form.

Open the API health check first. The API runs on a free plan, and if it has been idle the first
request can take up to a minute while it wakes up.

Use a desktop browser. Use a private window for the admin, so the customer and the admin can be
signed in at the same time.

## 1. Create your own account (4 minutes)

This tests sign-up, the verification email and the identity check (KYC) with your own details.

1. Open the web app, go to the sign-up page from the sign-in page, and use an email address you
   can read.
2. Open the verification email and confirm your address.
3. Before you verify your identity, look around: you can create wallets, beneficiaries and rules,
   but money actions are locked with a note that explains why. The API enforces this too.
4. Open **Verify your identity**. Enter your country and phone number, then use the identity
   provider's sandbox test BVN **54651333604**, then take a selfie with your camera for the
   liveness check. Your identity check is approved.

## 2. Open your salary account (1 minute)

1. On the **Dashboard**, the **Salary account** card asks for the BVN or NIN you verified. Enter
   the same test BVN, **54651333604**, and choose **Get my salary account**.
2. Within a minute the card shows a bank and account number. This is a real sandbox virtual
   account from HePaid. PaySplit passes the BVN to HePaid and never stores it.

## 3. Set up where the salary goes (4 minutes)

1. Open **Destinations**.
2. Under wallets, choose **Create wallet**. For example, name it "Savings" with a target of
   ₦100,000.
3. Under beneficiaries, choose **Add beneficiary**. Pick a bank and enter a 10-digit account
   number. PaySplit looks the account up with the bank and fills in the account name before you
   save.
4. Open **Rules** and choose **Create split rule** twice:
   - 10% (percentage of salary) to the Savings wallet.
   - A fixed ₦5,000 to the beneficiary.
5. Choose **Review and activate**. The review shows exactly how a salary would be split before
   the rules go live. Rules that add up to more than the salary are refused.

## 4. Send the customer a salary (4 minutes)

**Why an admin funds the account.** In real life, the employer pays the salary into the salary
account by bank transfer. In the sandbox, the employer's bank would be Monnify's bank simulator
(HePaid runs on Monnify), but the simulator currently blocks most visitors. So PaySplit's admin
area has a **test pay-in**: the admin pays the customer's salary on HePaid's sandbox checkout
with a test card, and it arrives exactly as an employer's payment would, as salary received that
triggers the split. Test pay-ins work only in the sandbox and are labelled as test pay-ins
everywhere.

1. In a private window, sign in with the **demo admin** login. Admins land on the admin area.
2. Open **Test pay-ins** and choose **New test pay-in**.
3. Pick your own customer account, enter an amount (for example ₦50,000), choose **Review pay-in**, then
   **Start test pay-in**.
4. On the pay-in page, choose **Pay in the sandbox**. This opens HePaid's sandbox checkout. Pay
   with the gateway's public test card:

   | Field | Value |
   | --- | --- |
   | Card number | 4111 1111 1111 1111 |
   | Expiry | 10/27 |
   | CVV | 123 |
   | PIN (if asked) | 1234 |

5. The checkout brings you back to the pay-in page. PaySplit checks HePaid for the payment about
   once a minute, so the status changes to confirmed within one to two minutes. Refresh the page
   to see it.

## 5. Watch the split run (2 minutes)

1. Back in your customer window, refresh the **Dashboard**. The salary has arrived and been split
   automatically.
2. Open **Splits** and then the newest split. It lists each rule in the order it ran and what it
   moved:
   - The 10% went to the Savings wallet straight away (a move inside PaySplit's ledger).
   - The ₦5,000 went out as a bank transfer to the beneficiary. It shows as on the way, then sent
     or failed. See "Known limits" below.
   - What is left stays in the salary account. Amounts are rounded down to the kobo, so a split
     never pays out more than arrived.
3. **Run split now** on the Splits page only splits salary that hasn't been split yet. Try it
   right after the automatic split: it has nothing left to split from rules that already ran, and
   pressing it twice never runs the same split twice.

## 6. Check the records (3 minutes)

As the customer:

1. **Transactions** lists every movement. Filter it by type, status or date, and open one to see
   its details.
2. On a completed transaction, choose **Download receipt (PDF)**.
3. Choose **Download statement** to get a PDF or CSV statement for a date range. Opening balance
   plus money in minus money out equals the closing balance.
4. **Settings** shows the profile, email preferences, change password and sign out everywhere.

As the admin:

1. **Users** lists customers with their identity check and salary account status.
2. **Salary payments** lists confirmed pay-ins and the rules that split each one.
3. **Audit log** shows who did what and when: sign-ins, rule changes, the test pay-in and the
   transfers you just triggered.

## Known limits

- **Shared payment sandbox.** The HePaid test key in the brief is shared by every candidate, so
  its test balance is shared too. A beneficiary transfer can fail if that balance is empty. When
  it does, the split shows the transfer as failed and the money goes back to the salary account,
  so nothing is lost. Wallet moves never depend on the provider.
- **No webhooks.** Candidates can't open the HePaid console, so there is no webhook signing
  secret. PaySplit checks HePaid for pay-ins about once a minute and checks transfer status on a
  schedule instead.
- **The identity check is set up for the sandbox.** Any valid sandbox BVN or NIN plus a live
  selfie passes. Production would also match the name and date of birth, and match the selfie to
  the ID photo.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| The site is slow or shows an error on the first load | The API was asleep. Open the health check link, wait for `{"status":"ok"}`, then try again. |
| "Too many attempts" | Rate limits protect sign-in and other sensitive actions. Wait a few minutes, then try again. |
| The salary account card still says it is opening | Wait a minute and refresh. If it shows an error, choose to try again with the same test BVN. |
| The test pay-in stays pending | Wait two minutes and refresh the pay-in page. If the checkout said the payment failed, start a new test pay-in. |
| The beneficiary transfer failed | Expected if the shared sandbox balance is empty (see Known limits). The money is back in the salary account. |
| No verification email | Check spam. You can ask for a new link from the email verification page. |
