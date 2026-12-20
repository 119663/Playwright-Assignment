# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/register.spec.ts >> Navigate to signup page and register a new user
- Location: tests/ui/register.spec.ts:8:5

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Logged in as Electa')
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" with timeout 5000ms
  - waiting for getByText('Logged in as Electa')

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - banner [ref=e2]:
    - generic [ref=e5]:
      - link [ref=e8] [cursor=pointer]:
        - /url: /
        - img [ref=e9]
      - list [ref=e12]:
        - listitem [ref=e13]:
          - link [ref=e14] [cursor=pointer]:
            - /url: /
            - generic [ref=e15]: 
            - text: Home
        - listitem [ref=e16]:
          - link [ref=e17] [cursor=pointer]:
            - /url: /products
            - generic [ref=e18]: 
            - text: Products
        - listitem [ref=e19]:
          - link [ref=e20] [cursor=pointer]:
            - /url: /view_cart
            - generic [ref=e21]: 
            - text: Cart
        - listitem [ref=e22]:
          - link [ref=e23] [cursor=pointer]:
            - /url: /login
            - generic [ref=e24]: 
            - text: Signup / Login
        - listitem [ref=e25]:
          - link [ref=e26] [cursor=pointer]:
            - /url: /test_cases
            - generic [ref=e27]: 
            - text: Test Cases
        - listitem [ref=e28]:
          - link [ref=e29] [cursor=pointer]:
            - /url: /api_list
            - generic [ref=e30]: 
            - text: API Testing
        - listitem [ref=e31]:
          - link [ref=e32] [cursor=pointer]:
            - /url: https://www.youtube.com/c/AutomationExercise
            - generic [ref=e33]: 
            - text: Video Tutorials
        - listitem [ref=e34]:
          - link [ref=e35] [cursor=pointer]:
            - /url: /contact_us
            - generic [ref=e36]: 
            - text: Contact us
  - generic [ref=e40]:
    - heading [level=2] [ref=e41]: Account Created!
    - paragraph [ref=e42]:
      - text: Congratulations! Your new account has been successfully created!
      - link [ref=e43] [cursor=pointer]:
        - img [ref=e45]
        - text: Account Creation Software
    - paragraph [ref=e47]:
      - text: You can now take advantage of member privileges to enhance your online
      - link [ref=e48] [cursor=pointer]:
        - /url: "#"
        - img [ref=e49]
        - text: shopping
      - text: experience with us.
    - link [ref=e52] [cursor=pointer]:
      - /url: /
      - text: Continue
  - contentinfo [ref=e53]:
    - generic [ref=e58]:
      - heading [level=2] [ref=e59]: Subscription
      - generic [ref=e60]:
        - textbox [ref=e61]:
          - /placeholder: Your email address
        - button [ref=e62] [cursor=pointer]:
          - generic [ref=e63]: 
        - paragraph [ref=e64]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e68]:
      - text: Copyright © 2021 All rights reserved
      - link [ref=e69] [cursor=pointer]:
        - img [ref=e71]
        - text: Copyright Protection Services
    - insertion [ref=e74]:
      - generic [ref=e77]:
        - heading [level=2] [ref=e79]: Discover more
        - link [ref=e80] [cursor=pointer]:
          - generic [ref=e81]: API Testing Tools
          - img [ref=e83]
        - link [ref=e85] [cursor=pointer]:
          - generic [ref=e86]: Software Testing Services
          - img [ref=e88]
        - link [ref=e90] [cursor=pointer]:
          - generic [ref=e91]: Test Case Management
          - img [ref=e93]
  - text: 
```

# Test source

```ts
  1  | import {test, expect} from '@playwright/test';
  2  | import SignupPage from '../../pages/signup';
  3  | import SignupForm from '../../pages/signupform';
  4  | import DeleteAccountPage from '../../pages/deleteaccount';
  5  | import { de, faker} from '@faker-js/faker';
  6  | import { time } from 'node:console';
  7  | 
  8  | test("Navigate to signup page and register a new user", async ({page}) => {
  9  |     test.setTimeout(60000);
  10 |     await page.goto('https://www.automationexercise.com/');
  11 |     await page.locator('//a[@href="/login"]').click();
  12 | 
  13 |     await expect(page).toHaveTitle('Automation Exercise - Signup / Login');
  14 |     await expect(page.getByText('New User Signup!')).toBeVisible();
  15 | 
  16 |     //signup
  17 |     const signupPage = new SignupPage(page);
  18 |     const name = faker.person.firstName();
  19 |     const email = faker.internet.email();
  20 | 
  21 |     await signupPage.signup(name, email);
  22 | 
  23 |     await expect(page).toHaveTitle('Automation Exercise - Signup');
  24 | 
  25 |     //fill signup form
  26 |     const fillSignupForm = new SignupForm(page);
  27 |     const password = faker.internet.password();
  28 |     const firstName = faker.person.firstName();
  29 |     const lastName = faker.person.lastName();
  30 |     const company = faker.company.name();
  31 |     const address1 = faker.location.streetAddress();
  32 |     const address2 = faker.location.secondaryAddress();
  33 |     const country = 'India';
  34 |     const state = faker.location.state();
  35 |     const city = faker.location.city();
  36 |     const zipcode = faker.location.zipCode();
  37 |     const mobileNumber = faker.phone.number({style: 'mobile'});
  38 |     
  39 |     await fillSignupForm.fillSignupForm(password, firstName, lastName, company, address1, address2, country, state, city, zipcode, mobileNumber);
  40 | 
  41 |     await expect(page.getByText('Account Created!')).toBeVisible();
  42 |     await fillSignupForm.continueButton.click();
  43 | 
> 44 |     await expect(page.getByText('Logged in as ' + name)).toBeVisible();
     |                                                          ^ Error: expect(locator).toBeVisible() failed
  45 | 
  46 | 
  47 |     //delete account
  48 |     const deleteAccountPage = new DeleteAccountPage(page);
  49 |     await deleteAccountPage.deleteAccount();
  50 |     await deleteAccountPage.deleteContinueButton.click();
  51 | 
  52 |     await expect(page).toHaveTitle('Automation Exercise');
  53 | 
  54 | 
  55 | })
  56 | 
```