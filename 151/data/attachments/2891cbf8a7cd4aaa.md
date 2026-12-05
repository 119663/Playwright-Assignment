# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> View product details
- Location: tests/ui/products.spec.ts:23:5

# Error details

```
Error: expect(page).toHaveTitle(expected) failed

Expected: "Automation Exercise - All Products"
Received: "Automation Exercise"
Timeout:  5000ms

Call log:
  - Expect "toHaveTitle" with timeout 5000ms
    14 × unexpected value "Automation Exercise"

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - banner [ref=e2]:
    - generic [ref=e5]:
      - link [ref=e8]:
        - /url: /
        - img [ref=e9]
      - list [ref=e12]:
        - listitem [ref=e13]:
          - link [ref=e14]:
            - /url: /
            - generic [ref=e15]: 
            - text: Home
        - listitem [ref=e16]:
          - link [active] [ref=e17]:
            - /url: /products
            - generic [ref=e18]: 
            - text: Products
        - listitem [ref=e19]:
          - link [ref=e20]:
            - /url: /view_cart
            - generic [ref=e21]: 
            - text: Cart
        - listitem [ref=e22]:
          - link [ref=e23]:
            - /url: /login
            - generic [ref=e24]: 
            - text: Signup / Login
        - listitem [ref=e25]:
          - link [ref=e26]:
            - /url: /test_cases
            - generic [ref=e27]: 
            - text: Test Cases
        - listitem [ref=e28]:
          - link [ref=e29]:
            - /url: /api_list
            - generic [ref=e30]: 
            - text: API Testing
        - listitem [ref=e31]:
          - link [ref=e32]:
            - /url: https://www.youtube.com/c/AutomationExercise
            - generic [ref=e33]: 
            - text: Video Tutorials
        - listitem [ref=e34]:
          - link [ref=e35]:
            - /url: /contact_us
            - generic [ref=e36]: 
            - text: Contact us
  - generic [ref=e41]:
    - list [ref=e42]:
      - listitem [ref=e43] [cursor=pointer]
      - listitem [ref=e44] [cursor=pointer]
      - listitem [ref=e45] [cursor=pointer]
    - generic [ref=e46]:
      - generic [ref=e47]:
        - heading [level=1] [ref=e48]: AutomationExercise
        - heading [level=2] [ref=e49]: Full-Fledged practice website for Automation Engineers
        - paragraph [ref=e50]: All QA engineers can use this website for automation practice and API testing either they are at beginner or advance level. This is for everybody to help them brush up their automation skills.
        - link [ref=e51]:
          - /url: /test_cases
          - button [ref=e52] [cursor=pointer]: Test Cases
        - link [ref=e53]:
          - /url: /api_list
          - button [ref=e54] [cursor=pointer]: APIs list for practice
      - img [ref=e56]
    - link [ref=e57]:
      - /url: "#slider-carousel"
      - generic [ref=e58]: 
    - link [ref=e59]:
      - /url: "#slider-carousel"
      - generic [ref=e60]: 
  - generic [ref=e63]:
    - generic [ref=e65]:
      - heading [level=2] [ref=e66]: Category
      - generic [ref=e67]:
        - heading [level=4] [ref=e70]:
          - link [ref=e71]:
            - /url: "#Women"
            - generic [ref=e73]: 
            - text: Women
        - heading [level=4] [ref=e76]:
          - link [ref=e77]:
            - /url: "#Men"
            - generic [ref=e79]: 
            - text: Men
        - heading [level=4] [ref=e82]:
          - link [ref=e83]:
            - /url: "#Kids"
            - generic [ref=e85]: 
            - text: Kids
      - insertion [ref=e87]:
        - iframe [ref=e89]:
          - generic [active] [ref=f7e1]:
            - generic [ref=f7e6]:
              - generic [ref=f7e7]:
                - generic "Joy Wave Digital" [ref=f7e9]:
                  - link "Activate your account to start" [ref=f7e10] [cursor=pointer]:
                    - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=Cp_FSuQ0Ua76LI-OSur8Ph_na6Q29ntbniAGooYPgiRaq243T1w4QASD9tJ6VAWC7BqAB9aH7kUPIAQGpAjnUQUPJ12c-qAMByAPLBKoEigJP0IIydSrHHGXi9T28HigyKPNfWuFwaSeX7TnHUGJ61qOMd7HXWd2kIHaFcXW72OesGwzBVplV4MiPRNiBQN3S18bO_Obz-v3s081lUSEPj8VVav5nvpsiWtcBPwaHNxh0zKVoZ3Pqx0Fer-uEeCeb1kdWFKNE_VQ4s27MbGHS0MvewzSiA2xrf7BHCyb-ZE3bz4OM8QnXLTuPeoJYHwEksDF3mjYLPL2rSoH523KPm8lfHtkgrHA8o81ANyuc3GiUpSS1lT9vgFIL1NxjPuH_XLuY1roScU2ILZ6aOSzkGB3HaR5duqrsDpUbudtuvRU-27D2LTc_F8Q4jGrZGSNqbaR4mox628I8EcAEhqyP7dgFiAXfqqTtWIAH9dnL8R2oB6nrsQKoB6fMsQKoB-LYsQKoB6jtsQKoB6a-G6gHzM6xAqgH89EbqAeW2BuoB6qbsQKoB47OG6gHk9gbqAfw4BuoB-6WsQKoB6--sQKoB5_hsQKoB6brsQKoB9XJG6gH2baxAqgHmgaoB_-esQKoB9-fsQKoB_jCsQKoB_vCsQLYBwHSCDMIgGEQARifAzIIioKAgICAgAg6D4BAgMCAgICAqIACqIOAGEi9_cE6WLCls_OrvJgDYAGxCc7mas1d_8ZJgAoBmAsByAsBogwLKgYKBPbysQKQAQGqDQJHQsgNAeoNEwiW0LPzq7yYAxVjie4BHYe8Nt2IDgnYEwyIFArQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRICsFMYASIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMI_suz86u8mAMVY4nuAR2HvDbdEAEYASAAEgLIffD_BwE&num=1&cid=CAQSmQIAogo4dYY-kn7A2hMqNLbHcYGKlSw5SkNf9WyEbrwyByqvMlPSAtTgBVEb6mbyCsXwLri8NipyznClc71tYjHo99761Jq9CZDvQsCqa7UMqZt1d9dRl-edLX_NLzGrMp2jQywMmbqNeQCLiAQYEhW00DXh6l2iAER3iWMeKyBo3tne0HcZTQDZPUHt4iXKvRUndgZtAJl2SduDPfOtiGD8FHIEHXvSoqd9CvOlsArZlgc6G_Gady9n-TZHJKr7pH6bjNFy_wBfUhNdaxmOfW3zVr-_oMClrGIxwsSXg2sSN2JS56AjSu6IHjmrK9At67kTwzV98TUgY6NnBZLzrZ5GyOWQ2MvNcDwCAJBtJ68uJjUsooPMpsWAhBgB&sig=AOD64_3HnRvWwPf590EbCXGkry-j9jFu2g&rf=1&nb=0&adurl=https://joywavedigital.com/%3Fcampaignid%3D23851504991%26ggplacement%3Dwww.automationexercise.com%26ggadid%3D810671245125%26ggdev%3Dc%26ggdevmodel%3D%26ggadpos%3D%26locint%3D%26locphy%3D2826%26wizard%3D%7Bgclid%7D%26lang%3Den%26ccountry%3Dgb%26gad_source%3D5%26gad_campaignid%3D23851504991
                    - text: Activate your
                    - text: account to start
                - generic [ref=f7e11]:
                  - link "Activate your account and you are set" [ref=f7e13] [cursor=pointer]:
                    - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=Cp_FSuQ0Ua76LI-OSur8Ph_na6Q29ntbniAGooYPgiRaq243T1w4QASD9tJ6VAWC7BqAB9aH7kUPIAQGpAjnUQUPJ12c-qAMByAPLBKoEigJP0IIydSrHHGXi9T28HigyKPNfWuFwaSeX7TnHUGJ61qOMd7HXWd2kIHaFcXW72OesGwzBVplV4MiPRNiBQN3S18bO_Obz-v3s081lUSEPj8VVav5nvpsiWtcBPwaHNxh0zKVoZ3Pqx0Fer-uEeCeb1kdWFKNE_VQ4s27MbGHS0MvewzSiA2xrf7BHCyb-ZE3bz4OM8QnXLTuPeoJYHwEksDF3mjYLPL2rSoH523KPm8lfHtkgrHA8o81ANyuc3GiUpSS1lT9vgFIL1NxjPuH_XLuY1roScU2ILZ6aOSzkGB3HaR5duqrsDpUbudtuvRU-27D2LTc_F8Q4jGrZGSNqbaR4mox628I8EcAEhqyP7dgFiAXfqqTtWIAH9dnL8R2oB6nrsQKoB6fMsQKoB-LYsQKoB6jtsQKoB6a-G6gHzM6xAqgH89EbqAeW2BuoB6qbsQKoB47OG6gHk9gbqAfw4BuoB-6WsQKoB6--sQKoB5_hsQKoB6brsQKoB9XJG6gH2baxAqgHmgaoB_-esQKoB9-fsQKoB_jCsQKoB_vCsQLYBwHSCDMIgGEQARifAzIIioKAgICAgAg6D4BAgMCAgICAqIACqIOAGEi9_cE6WLCls_OrvJgDYAGxCc7mas1d_8ZJgAoBmAsByAsBogwLKgYKBPbysQKQAQGqDQJHQsgNAeoNEwiW0LPzq7yYAxVjie4BHYe8Nt2IDgnYEwyIFArQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRICsFMYASIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMI_suz86u8mAMVY4nuAR2HvDbdEAEYASAAEgLIffD_BwE&num=1&cid=CAQSmQIAogo4dYY-kn7A2hMqNLbHcYGKlSw5SkNf9WyEbrwyByqvMlPSAtTgBVEb6mbyCsXwLri8NipyznClc71tYjHo99761Jq9CZDvQsCqa7UMqZt1d9dRl-edLX_NLzGrMp2jQywMmbqNeQCLiAQYEhW00DXh6l2iAER3iWMeKyBo3tne0HcZTQDZPUHt4iXKvRUndgZtAJl2SduDPfOtiGD8FHIEHXvSoqd9CvOlsArZlgc6G_Gady9n-TZHJKr7pH6bjNFy_wBfUhNdaxmOfW3zVr-_oMClrGIxwsSXg2sSN2JS56AjSu6IHjmrK9At67kTwzV98TUgY6NnBZLzrZ5GyOWQ2MvNcDwCAJBtJ68uJjUsooPMpsWAhBgB&sig=AOD64_3HnRvWwPf590EbCXGkry-j9jFu2g&rf=1&nb=7&adurl=https://joywavedigital.com/%3Fcampaignid%3D23851504991%26ggplacement%3Dwww.automationexercise.com%26ggadid%3D810671245125%26ggdev%3Dc%26ggdevmodel%3D%26ggadpos%3D%26locint%3D%26locphy%3D2826%26wizard%3D%7Bgclid%7D%26lang%3Den%26ccountry%3Dgb%26gad_source%3D5%26gad_campaignid%3D23851504991
                    - text: Activate your account
                    - text: and you are set
                  - link [ref=f7e14] [cursor=pointer]:
                    - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=Cp_FSuQ0Ua76LI-OSur8Ph_na6Q29ntbniAGooYPgiRaq243T1w4QASD9tJ6VAWC7BqAB9aH7kUPIAQGpAjnUQUPJ12c-qAMByAPLBKoEigJP0IIydSrHHGXi9T28HigyKPNfWuFwaSeX7TnHUGJ61qOMd7HXWd2kIHaFcXW72OesGwzBVplV4MiPRNiBQN3S18bO_Obz-v3s081lUSEPj8VVav5nvpsiWtcBPwaHNxh0zKVoZ3Pqx0Fer-uEeCeb1kdWFKNE_VQ4s27MbGHS0MvewzSiA2xrf7BHCyb-ZE3bz4OM8QnXLTuPeoJYHwEksDF3mjYLPL2rSoH523KPm8lfHtkgrHA8o81ANyuc3GiUpSS1lT9vgFIL1NxjPuH_XLuY1roScU2ILZ6aOSzkGB3HaR5duqrsDpUbudtuvRU-27D2LTc_F8Q4jGrZGSNqbaR4mox628I8EcAEhqyP7dgFiAXfqqTtWIAH9dnL8R2oB6nrsQKoB6fMsQKoB-LYsQKoB6jtsQKoB6a-G6gHzM6xAqgH89EbqAeW2BuoB6qbsQKoB47OG6gHk9gbqAfw4BuoB-6WsQKoB6--sQKoB5_hsQKoB6brsQKoB9XJG6gH2baxAqgHmgaoB_-esQKoB9-fsQKoB_jCsQKoB_vCsQLYBwHSCDMIgGEQARifAzIIioKAgICAgAg6D4BAgMCAgICAqIACqIOAGEi9_cE6WLCls_OrvJgDYAGxCc7mas1d_8ZJgAoBmAsByAsBogwLKgYKBPbysQKQAQGqDQJHQsgNAeoNEwiW0LPzq7yYAxVjie4BHYe8Nt2IDgnYEwyIFArQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRICsFMYASIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMI_suz86u8mAMVY4nuAR2HvDbdEAEYASAAEgLIffD_BwE&num=1&cid=CAQSmQIAogo4dYY-kn7A2hMqNLbHcYGKlSw5SkNf9WyEbrwyByqvMlPSAtTgBVEb6mbyCsXwLri8NipyznClc71tYjHo99761Jq9CZDvQsCqa7UMqZt1d9dRl-edLX_NLzGrMp2jQywMmbqNeQCLiAQYEhW00DXh6l2iAER3iWMeKyBo3tne0HcZTQDZPUHt4iXKvRUndgZtAJl2SduDPfOtiGD8FHIEHXvSoqd9CvOlsArZlgc6G_Gady9n-TZHJKr7pH6bjNFy_wBfUhNdaxmOfW3zVr-_oMClrGIxwsSXg2sSN2JS56AjSu6IHjmrK9At67kTwzV98TUgY6NnBZLzrZ5GyOWQ2MvNcDwCAJBtJ68uJjUsooPMpsWAhBgB&sig=AOD64_3HnRvWwPf590EbCXGkry-j9jFu2g&rf=1&nb=8&adurl=https://joywavedigital.com/%3Fcampaignid%3D23851504991%26ggplacement%3Dwww.automationexercise.com%26ggadid%3D810671245125%26ggdev%3Dc%26ggdevmodel%3D%26ggadpos%3D%26locint%3D%26locphy%3D2826%26wizard%3D%7Bgclid%7D%26lang%3Den%26ccountry%3Dgb%26gad_source%3D5%26gad_campaignid%3D23851504991
                    - img [ref=f7e15]
              - generic "Joy Wave Digital" [ref=f7e17]:
                - link "Joy Wave Digital" [ref=f7e18] [cursor=pointer]:
                  - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=Cp_FSuQ0Ua76LI-OSur8Ph_na6Q29ntbniAGooYPgiRaq243T1w4QASD9tJ6VAWC7BqAB9aH7kUPIAQGpAjnUQUPJ12c-qAMByAPLBKoEigJP0IIydSrHHGXi9T28HigyKPNfWuFwaSeX7TnHUGJ61qOMd7HXWd2kIHaFcXW72OesGwzBVplV4MiPRNiBQN3S18bO_Obz-v3s081lUSEPj8VVav5nvpsiWtcBPwaHNxh0zKVoZ3Pqx0Fer-uEeCeb1kdWFKNE_VQ4s27MbGHS0MvewzSiA2xrf7BHCyb-ZE3bz4OM8QnXLTuPeoJYHwEksDF3mjYLPL2rSoH523KPm8lfHtkgrHA8o81ANyuc3GiUpSS1lT9vgFIL1NxjPuH_XLuY1roScU2ILZ6aOSzkGB3HaR5duqrsDpUbudtuvRU-27D2LTc_F8Q4jGrZGSNqbaR4mox628I8EcAEhqyP7dgFiAXfqqTtWIAH9dnL8R2oB6nrsQKoB6fMsQKoB-LYsQKoB6jtsQKoB6a-G6gHzM6xAqgH89EbqAeW2BuoB6qbsQKoB47OG6gHk9gbqAfw4BuoB-6WsQKoB6--sQKoB5_hsQKoB6brsQKoB9XJG6gH2baxAqgHmgaoB_-esQKoB9-fsQKoB_jCsQKoB_vCsQLYBwHSCDMIgGEQARifAzIIioKAgICAgAg6D4BAgMCAgICAqIACqIOAGEi9_cE6WLCls_OrvJgDYAGxCc7mas1d_8ZJgAoBmAsByAsBogwLKgYKBPbysQKQAQGqDQJHQsgNAeoNEwiW0LPzq7yYAxVjie4BHYe8Nt2IDgnYEwyIFArQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRICsFMYASIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMI_suz86u8mAMVY4nuAR2HvDbdEAEYASAAEgLIffD_BwE&num=1&cid=CAQSmQIAogo4dYY-kn7A2hMqNLbHcYGKlSw5SkNf9WyEbrwyByqvMlPSAtTgBVEb6mbyCsXwLri8NipyznClc71tYjHo99761Jq9CZDvQsCqa7UMqZt1d9dRl-edLX_NLzGrMp2jQywMmbqNeQCLiAQYEhW00DXh6l2iAER3iWMeKyBo3tne0HcZTQDZPUHt4iXKvRUndgZtAJl2SduDPfOtiGD8FHIEHXvSoqd9CvOlsArZlgc6G_Gady9n-TZHJKr7pH6bjNFy_wBfUhNdaxmOfW3zVr-_oMClrGIxwsSXg2sSN2JS56AjSu6IHjmrK9At67kTwzV98TUgY6NnBZLzrZ5GyOWQ2MvNcDwCAJBtJ68uJjUsooPMpsWAhBgB&sig=AOD64_3HnRvWwPf590EbCXGkry-j9jFu2g&rf=1&nb=1&adurl=https://joywavedigital.com/%3Fcampaignid%3D23851504991%26ggplacement%3Dwww.automationexercise.com%26ggadid%3D810671245125%26ggdev%3Dc%26ggdevmodel%3D%26ggadpos%3D%26locint%3D%26locphy%3D2826%26wizard%3D%7Bgclid%7D%26lang%3Den%26ccountry%3Dgb%26gad_source%3D5%26gad_campaignid%3D23851504991
            - img [ref=f7e22] [cursor=pointer]
            - button [ref=f7e26] [cursor=pointer]:
              - img [ref=f7e27]
            - iframe
      - generic [ref=e90]:
        - heading [level=2] [ref=e91]: Brands
        - list [ref=e93]:
          - listitem [ref=e94]:
            - link [ref=e95]:
              - /url: /brand_products/Polo
              - generic [ref=e96]: (6)
              - text: Polo
          - listitem [ref=e97]:
            - link [ref=e98]:
              - /url: /brand_products/H&M
              - generic [ref=e99]: (5)
              - text: H&M
          - listitem [ref=e100]:
            - link [ref=e101]:
              - /url: /brand_products/Madame
              - generic [ref=e102]: (5)
              - text: Madame
          - listitem [ref=e103]:
            - link [ref=e104]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e105]: (3)
              - text: Mast & Harbour
          - listitem [ref=e106]:
            - link [ref=e107]:
              - /url: /brand_products/Babyhug
              - generic [ref=e108]: (4)
              - text: Babyhug
          - listitem [ref=e109]:
            - link [ref=e110]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e111]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e112]:
            - link [ref=e113]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e114]: (3)
              - text: Kookie Kids
          - listitem [ref=e115]:
            - link [ref=e116]:
              - /url: /brand_products/Biba
              - generic [ref=e117]: (5)
              - text: Biba
    - generic [ref=e118]:
      - generic [ref=e119]:
        - heading [level=2] [ref=e120]: Features Items
        - generic [ref=e122]:
          - generic [ref=e123]:
            - generic [ref=e124]:
              - img [ref=e125]
              - heading [level=2] [ref=e126]: Rs. 500
              - paragraph [ref=e127]: Blue Top
              - generic [ref=e128] [cursor=pointer]:
                - generic [ref=e129]: 
                - text: Add to cart
            - generic [ref=e130]:
              - heading [level=2] [ref=e131]: Rs. 500
              - paragraph [ref=e132]: Blue Top
              - generic [ref=e133] [cursor=pointer]:
                - generic [ref=e134]: 
                - text: Add to cart
          - list [ref=e136]:
            - listitem [ref=e137]:
              - link [ref=e138]:
                - /url: /product_details/1
                - generic [ref=e139]: 
                - text: View Product
        - generic [ref=e141]:
          - generic [ref=e142]:
            - generic [ref=e143]:
              - img [ref=e144]
              - heading [level=2] [ref=e145]: Rs. 400
              - paragraph [ref=e146]:
                - text: Men
                - link [ref=e147] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e148]
                  - text: Tshirt
                - link [ref=e150] [cursor=pointer]:
                  - img [ref=e152]
                  - text: Shop T-Shirts
              - generic [ref=e154] [cursor=pointer]:
                - generic [ref=e155]: 
                - text: Add to cart
            - generic [ref=e156]:
              - heading [level=2] [ref=e157]: Rs. 400
              - paragraph [ref=e158]: Men Tshirt
              - generic [ref=e159] [cursor=pointer]:
                - generic [ref=e160]: 
                - text: Add to cart
          - list [ref=e162]:
            - listitem [ref=e163]:
              - link [ref=e164]:
                - /url: /product_details/2
                - generic [ref=e165]: 
                - text: View Product
        - generic [ref=e167]:
          - generic [ref=e168]:
            - generic [ref=e169]:
              - img [ref=e170]
              - heading [level=2] [ref=e171]: Rs. 1000
              - paragraph [ref=e172]: Sleeveless Dress
              - generic [ref=e173] [cursor=pointer]:
                - generic [ref=e174]: 
                - text: Add to cart
            - generic [ref=e175]:
              - heading [level=2] [ref=e176]: Rs. 1000
              - paragraph [ref=e177]: Sleeveless Dress
              - generic [ref=e178] [cursor=pointer]:
                - generic [ref=e179]: 
                - text: Add to cart
          - list [ref=e181]:
            - listitem [ref=e182]:
              - link [ref=e183]:
                - /url: /product_details/3
                - generic [ref=e184]: 
                - text: View Product
        - generic [ref=e186]:
          - generic [ref=e187]:
            - generic [ref=e188]:
              - img [ref=e189]
              - heading [level=2] [ref=e190]: Rs. 1500
              - paragraph [ref=e191]: Stylish Dress
              - generic [ref=e192] [cursor=pointer]:
                - generic [ref=e193]: 
                - text: Add to cart
            - generic [ref=e194]:
              - heading [level=2] [ref=e195]: Rs. 1500
              - paragraph [ref=e196]: Stylish Dress
              - generic [ref=e197] [cursor=pointer]:
                - generic [ref=e198]: 
                - text: Add to cart
          - list [ref=e200]:
            - listitem [ref=e201]:
              - link [ref=e202]:
                - /url: /product_details/4
                - generic [ref=e203]: 
                - text: View Product
        - generic [ref=e205]:
          - generic [ref=e206]:
            - generic [ref=e207]:
              - img [ref=e208]
              - heading [level=2] [ref=e209]: Rs. 600
              - paragraph [ref=e210]: Winter Top
              - generic [ref=e211] [cursor=pointer]:
                - generic [ref=e212]: 
                - text: Add to cart
            - generic [ref=e213]:
              - heading [level=2] [ref=e214]: Rs. 600
              - paragraph [ref=e215]: Winter Top
              - generic [ref=e216] [cursor=pointer]:
                - generic [ref=e217]: 
                - text: Add to cart
          - list [ref=e219]:
            - listitem [ref=e220]:
              - link [ref=e221]:
                - /url: /product_details/5
                - generic [ref=e222]: 
                - text: View Product
        - generic [ref=e224]:
          - generic [ref=e225]:
            - generic [ref=e226]:
              - img [ref=e227]
              - heading [level=2] [ref=e228]: Rs. 400
              - paragraph [ref=e229]: Summer White Top
              - generic [ref=e230] [cursor=pointer]:
                - generic [ref=e231]: 
                - text: Add to cart
            - generic [ref=e232]:
              - heading [level=2] [ref=e233]: Rs. 400
              - paragraph [ref=e234]: Summer White Top
              - generic [ref=e235] [cursor=pointer]:
                - generic [ref=e236]: 
                - text: Add to cart
          - list [ref=e238]:
            - listitem [ref=e239]:
              - link [ref=e240]:
                - /url: /product_details/6
                - generic [ref=e241]: 
                - text: View Product
        - generic [ref=e243]:
          - generic [ref=e244]:
            - generic [ref=e245]:
              - img [ref=e246]
              - heading [level=2] [ref=e247]: Rs. 1000
              - paragraph [ref=e248]: Madame Top For Women
              - generic [ref=e249] [cursor=pointer]:
                - generic [ref=e250]: 
                - text: Add to cart
            - generic [ref=e251]:
              - heading [level=2] [ref=e252]: Rs. 1000
              - paragraph [ref=e253]: Madame Top For Women
              - generic [ref=e254] [cursor=pointer]:
                - generic [ref=e255]: 
                - text: Add to cart
          - list [ref=e257]:
            - listitem [ref=e258]:
              - link [ref=e259]:
                - /url: /product_details/7
                - generic [ref=e260]: 
                - text: View Product
        - generic [ref=e262]:
          - generic [ref=e263]:
            - generic [ref=e264]:
              - img [ref=e265]
              - heading [level=2] [ref=e266]: Rs. 700
              - paragraph [ref=e267]: Fancy Green Top
              - generic [ref=e268] [cursor=pointer]:
                - generic [ref=e269]: 
                - text: Add to cart
            - generic [ref=e270]:
              - heading [level=2] [ref=e271]: Rs. 700
              - paragraph [ref=e272]: Fancy Green Top
              - generic [ref=e273] [cursor=pointer]:
                - generic [ref=e274]: 
                - text: Add to cart
          - list [ref=e276]:
            - listitem [ref=e277]:
              - link [ref=e278]:
                - /url: /product_details/8
                - generic [ref=e279]: 
                - text: View Product
        - generic [ref=e281]:
          - generic [ref=e282]:
            - generic [ref=e283]:
              - img [ref=e284]
              - heading [level=2] [ref=e285]: Rs. 499
              - paragraph [ref=e286]: Sleeves Printed Top - White
              - generic [ref=e287] [cursor=pointer]:
                - generic [ref=e288]: 
                - text: Add to cart
            - generic [ref=e289]:
              - heading [level=2] [ref=e290]: Rs. 499
              - paragraph [ref=e291]: Sleeves Printed Top - White
              - generic [ref=e292] [cursor=pointer]:
                - generic [ref=e293]: 
                - text: Add to cart
          - list [ref=e295]:
            - listitem [ref=e296]:
              - link [ref=e297]:
                - /url: /product_details/11
                - generic [ref=e298]: 
                - text: View Product
        - generic [ref=e300]:
          - generic [ref=e301]:
            - generic [ref=e302]:
              - img [ref=e303]
              - heading [level=2] [ref=e304]: Rs. 359
              - paragraph [ref=e305]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e306] [cursor=pointer]:
                - generic [ref=e307]: 
                - text: Add to cart
            - generic [ref=e308]:
              - heading [level=2] [ref=e309]: Rs. 359
              - paragraph [ref=e310]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e311] [cursor=pointer]:
                - generic [ref=e312]: 
                - text: Add to cart
          - list [ref=e314]:
            - listitem [ref=e315]:
              - link [ref=e316]:
                - /url: /product_details/12
                - generic [ref=e317]: 
                - text: View Product
        - generic [ref=e319]:
          - generic [ref=e320]:
            - generic [ref=e321]:
              - img [ref=e322]
              - heading [level=2] [ref=e323]: Rs. 278
              - paragraph [ref=e324]: Frozen Tops For Kids
              - generic [ref=e325] [cursor=pointer]:
                - generic [ref=e326]: 
                - text: Add to cart
            - generic [ref=e327]:
              - heading [level=2] [ref=e328]: Rs. 278
              - paragraph [ref=e329]: Frozen Tops For Kids
              - generic [ref=e330] [cursor=pointer]:
                - generic [ref=e331]: 
                - text: Add to cart
          - list [ref=e333]:
            - listitem [ref=e334]:
              - link [ref=e335]:
                - /url: /product_details/13
                - generic [ref=e336]: 
                - text: View Product
        - generic [ref=e338]:
          - generic [ref=e339]:
            - generic [ref=e340]:
              - img [ref=e341]
              - heading [level=2] [ref=e342]: Rs. 679
              - paragraph [ref=e343]: Full Sleeves Top Cherry - Pink
              - generic [ref=e344] [cursor=pointer]:
                - generic [ref=e345]: 
                - text: Add to cart
            - generic [ref=e346]:
              - heading [level=2] [ref=e347]: Rs. 679
              - paragraph [ref=e348]: Full Sleeves Top Cherry - Pink
              - generic [ref=e349] [cursor=pointer]:
                - generic [ref=e350]: 
                - text: Add to cart
          - list [ref=e352]:
            - listitem [ref=e353]:
              - link [ref=e354]:
                - /url: /product_details/14
                - generic [ref=e355]: 
                - text: View Product
        - generic [ref=e357]:
          - generic [ref=e358]:
            - generic [ref=e359]:
              - img [ref=e360]
              - heading [level=2] [ref=e361]: Rs. 315
              - paragraph [ref=e362]: Printed Off Shoulder Top - White
              - generic [ref=e363] [cursor=pointer]:
                - generic [ref=e364]: 
                - text: Add to cart
            - generic [ref=e365]:
              - heading [level=2] [ref=e366]: Rs. 315
              - paragraph [ref=e367]: Printed Off Shoulder Top - White
              - generic [ref=e368] [cursor=pointer]:
                - generic [ref=e369]: 
                - text: Add to cart
          - list [ref=e371]:
            - listitem [ref=e372]:
              - link [ref=e373]:
                - /url: /product_details/15
                - generic [ref=e374]: 
                - text: View Product
        - generic [ref=e376]:
          - generic [ref=e377]:
            - generic [ref=e378]:
              - img [ref=e379]
              - heading [level=2] [ref=e380]: Rs. 478
              - paragraph [ref=e381]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e382] [cursor=pointer]:
                - generic [ref=e383]: 
                - text: Add to cart
            - generic [ref=e384]:
              - heading [level=2] [ref=e385]: Rs. 478
              - paragraph [ref=e386]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e387] [cursor=pointer]:
                - generic [ref=e388]: 
                - text: Add to cart
          - list [ref=e390]:
            - listitem [ref=e391]:
              - link [ref=e392]:
                - /url: /product_details/16
                - generic [ref=e393]: 
                - text: View Product
        - generic [ref=e395]:
          - generic [ref=e396]:
            - generic [ref=e397]:
              - img [ref=e398]
              - heading [level=2] [ref=e399]: Rs. 1200
              - paragraph [ref=e400]: Little Girls Mr. Panda Shirt
              - generic [ref=e401] [cursor=pointer]:
                - generic [ref=e402]: 
                - text: Add to cart
            - generic [ref=e403]:
              - heading [level=2] [ref=e404]: Rs. 1200
              - paragraph [ref=e405]: Little Girls Mr. Panda Shirt
              - generic [ref=e406] [cursor=pointer]:
                - generic [ref=e407]: 
                - text: Add to cart
          - list [ref=e409]:
            - listitem [ref=e410]:
              - link [ref=e411]:
                - /url: /product_details/18
                - generic [ref=e412]: 
                - text: View Product
        - generic [ref=e414]:
          - generic [ref=e415]:
            - generic [ref=e416]:
              - img [ref=e417]
              - heading [level=2] [ref=e418]: Rs. 1050
              - paragraph [ref=e419]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e420] [cursor=pointer]:
                - generic [ref=e421]: 
                - text: Add to cart
            - generic [ref=e422]:
              - heading [level=2] [ref=e423]: Rs. 1050
              - paragraph [ref=e424]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e425] [cursor=pointer]:
                - generic [ref=e426]: 
                - text: Add to cart
          - list [ref=e428]:
            - listitem [ref=e429]:
              - link [ref=e430]:
                - /url: /product_details/19
                - generic [ref=e431]: 
                - text: View Product
        - generic [ref=e433]:
          - generic [ref=e434]:
            - generic [ref=e435]:
              - img [ref=e436]
              - heading [level=2] [ref=e437]: Rs. 1190
              - paragraph [ref=e438]: Cotton Mull Embroidered Dress
              - generic [ref=e439] [cursor=pointer]:
                - generic [ref=e440]: 
                - text: Add to cart
            - generic [ref=e441]:
              - heading [level=2] [ref=e442]: Rs. 1190
              - paragraph [ref=e443]: Cotton Mull Embroidered Dress
              - generic [ref=e444] [cursor=pointer]:
                - generic [ref=e445]: 
                - text: Add to cart
          - list [ref=e447]:
            - listitem [ref=e448]:
              - link [ref=e449]:
                - /url: /product_details/20
                - generic [ref=e450]: 
                - text: View Product
        - generic [ref=e452]:
          - generic [ref=e453]:
            - generic [ref=e454]:
              - img [ref=e455]
              - heading [level=2] [ref=e456]: Rs. 1530
              - paragraph [ref=e457]: Blue Cotton Indie Mickey Dress
              - generic [ref=e458] [cursor=pointer]:
                - generic [ref=e459]: 
                - text: Add to cart
            - generic [ref=e460]:
              - heading [level=2] [ref=e461]: Rs. 1530
              - paragraph [ref=e462]: Blue Cotton Indie Mickey Dress
              - generic [ref=e463] [cursor=pointer]:
                - generic [ref=e464]: 
                - text: Add to cart
          - list [ref=e466]:
            - listitem [ref=e467]:
              - link [ref=e468]:
                - /url: /product_details/21
                - generic [ref=e469]: 
                - text: View Product
        - generic [ref=e471]:
          - generic [ref=e472]:
            - generic [ref=e473]:
              - img [ref=e474]
              - heading [level=2] [ref=e475]: Rs. 1600
              - paragraph [ref=e476]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e477] [cursor=pointer]:
                - generic [ref=e478]: 
                - text: Add to cart
            - generic [ref=e479]:
              - heading [level=2] [ref=e480]: Rs. 1600
              - paragraph [ref=e481]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e482] [cursor=pointer]:
                - generic [ref=e483]: 
                - text: Add to cart
          - list [ref=e485]:
            - listitem [ref=e486]:
              - link [ref=e487]:
                - /url: /product_details/22
                - generic [ref=e488]: 
                - text: View Product
        - generic [ref=e490]:
          - generic [ref=e491]:
            - generic [ref=e492]:
              - img [ref=e493]
              - heading [level=2] [ref=e494]: Rs. 1100
              - paragraph [ref=e495]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e496] [cursor=pointer]:
                - generic [ref=e497]: 
                - text: Add to cart
            - generic [ref=e498]:
              - heading [level=2] [ref=e499]: Rs. 1100
              - paragraph [ref=e500]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e501] [cursor=pointer]:
                - generic [ref=e502]: 
                - text: Add to cart
          - list [ref=e504]:
            - listitem [ref=e505]:
              - link [ref=e506]:
                - /url: /product_details/23
                - generic [ref=e507]: 
                - text: View Product
        - generic [ref=e509]:
          - generic [ref=e510]:
            - generic [ref=e511]:
              - img [ref=e512]
              - heading [level=2] [ref=e513]: Rs. 849
              - paragraph [ref=e514]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e515] [cursor=pointer]:
                - generic [ref=e516]: 
                - text: Add to cart
            - generic [ref=e517]:
              - heading [level=2] [ref=e518]: Rs. 849
              - paragraph [ref=e519]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e520] [cursor=pointer]:
                - generic [ref=e521]: 
                - text: Add to cart
          - list [ref=e523]:
            - listitem [ref=e524]:
              - link [ref=e525]:
                - /url: /product_details/24
                - generic [ref=e526]: 
                - text: View Product
        - generic [ref=e528]:
          - generic [ref=e529]:
            - generic [ref=e530]:
              - img [ref=e531]
              - heading [level=2] [ref=e532]: Rs. 1299
              - paragraph [ref=e533]:
                - text: Pure Cotton V-Neck
                - link [ref=e534] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e535]
                  - text: T-Shirt
              - generic [ref=e537] [cursor=pointer]:
                - generic [ref=e538]: 
                - text: Add to cart
            - generic [ref=e539]:
              - heading [level=2] [ref=e540]: Rs. 1299
              - paragraph [ref=e541]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e542] [cursor=pointer]:
                - generic [ref=e543]: 
                - text: Add to cart
          - list [ref=e545]:
            - listitem [ref=e546]:
              - link [ref=e547]:
                - /url: /product_details/28
                - generic [ref=e548]: 
                - text: View Product
        - generic [ref=e550]:
          - generic [ref=e551]:
            - generic [ref=e552]:
              - img [ref=e553]
              - heading [level=2] [ref=e554]: Rs. 1000
              - paragraph [ref=e555]: Green Side Placket Detail T-Shirt
              - generic [ref=e556] [cursor=pointer]:
                - generic [ref=e557]: 
                - text: Add to cart
            - generic [ref=e558]:
              - heading [level=2] [ref=e559]: Rs. 1000
              - paragraph [ref=e560]: Green Side Placket Detail T-Shirt
              - generic [ref=e561] [cursor=pointer]:
                - generic [ref=e562]: 
                - text: Add to cart
          - list [ref=e564]:
            - listitem [ref=e565]:
              - link [ref=e566]:
                - /url: /product_details/29
                - generic [ref=e567]: 
                - text: View Product
        - generic [ref=e569]:
          - generic [ref=e570]:
            - generic [ref=e571]:
              - img [ref=e572]
              - heading [level=2] [ref=e573]: Rs. 1500
              - paragraph [ref=e574]:
                - text: Premium Polo
                - link [ref=e575] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e576]
                  - text: T-Shirts
              - generic [ref=e578] [cursor=pointer]:
                - generic [ref=e579]: 
                - text: Add to cart
            - generic [ref=e580]:
              - heading [level=2] [ref=e581]: Rs. 1500
              - paragraph [ref=e582]: Premium Polo T-Shirts
              - generic [ref=e583] [cursor=pointer]:
                - generic [ref=e584]: 
                - text: Add to cart
          - list [ref=e586]:
            - listitem [ref=e587]:
              - link [ref=e588]:
                - /url: /product_details/30
                - generic [ref=e589]: 
                - text: View Product
        - generic [ref=e591]:
          - generic [ref=e592]:
            - generic [ref=e593]:
              - img [ref=e594]
              - heading [level=2] [ref=e595]: Rs. 850
              - paragraph [ref=e596]: Pure Cotton Neon Green Tshirt
              - generic [ref=e597] [cursor=pointer]:
                - generic [ref=e598]: 
                - text: Add to cart
            - generic [ref=e599]:
              - heading [level=2] [ref=e600]: Rs. 850
              - paragraph [ref=e601]: Pure Cotton Neon Green Tshirt
              - generic [ref=e602] [cursor=pointer]:
                - generic [ref=e603]: 
                - text: Add to cart
          - list [ref=e605]:
            - listitem [ref=e606]:
              - link [ref=e607]:
                - /url: /product_details/31
                - generic [ref=e608]: 
                - text: View Product
        - generic [ref=e610]:
          - generic [ref=e611]:
            - generic [ref=e612]:
              - img [ref=e613]
              - heading [level=2] [ref=e614]: Rs. 799
              - paragraph [ref=e615]: Soft Stretch Jeans
              - generic [ref=e616] [cursor=pointer]:
                - generic [ref=e617]: 
                - text: Add to cart
            - generic [ref=e618]:
              - heading [level=2] [ref=e619]: Rs. 799
              - paragraph [ref=e620]: Soft Stretch Jeans
              - generic [ref=e621] [cursor=pointer]:
                - generic [ref=e622]: 
                - text: Add to cart
          - list [ref=e624]:
            - listitem [ref=e625]:
              - link [ref=e626]:
                - /url: /product_details/33
                - generic [ref=e627]: 
                - text: View Product
        - generic [ref=e629]:
          - generic [ref=e630]:
            - generic [ref=e631]:
              - img [ref=e632]
              - heading [level=2] [ref=e633]: Rs. 1200
              - paragraph [ref=e634]: Regular Fit Straight Jeans
              - generic [ref=e635] [cursor=pointer]:
                - generic [ref=e636]: 
                - text: Add to cart
            - generic [ref=e637]:
              - heading [level=2] [ref=e638]: Rs. 1200
              - paragraph [ref=e639]: Regular Fit Straight Jeans
              - generic [ref=e640] [cursor=pointer]:
                - generic [ref=e641]: 
                - text: Add to cart
          - list [ref=e643]:
            - listitem [ref=e644]:
              - link [ref=e645]:
                - /url: /product_details/35
                - generic [ref=e646]: 
                - text: View Product
        - generic [ref=e648]:
          - generic [ref=e649]:
            - generic [ref=e650]:
              - img [ref=e651]
              - heading [level=2] [ref=e652]: Rs. 1400
              - paragraph [ref=e653]: Grunt Blue Slim Fit Jeans
              - generic [ref=e654] [cursor=pointer]:
                - generic [ref=e655]: 
                - text: Add to cart
            - generic [ref=e656]:
              - heading [level=2] [ref=e657]: Rs. 1400
              - paragraph [ref=e658]: Grunt Blue Slim Fit Jeans
              - generic [ref=e659] [cursor=pointer]:
                - generic [ref=e660]: 
                - text: Add to cart
          - list [ref=e662]:
            - listitem [ref=e663]:
              - link [ref=e664]:
                - /url: /product_details/37
                - generic [ref=e665]: 
                - text: View Product
        - generic [ref=e667]:
          - generic [ref=e668]:
            - generic [ref=e669]:
              - img [ref=e670]
              - heading [level=2] [ref=e671]: Rs. 2300
              - paragraph [ref=e672]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e673] [cursor=pointer]:
                - generic [ref=e674]: 
                - text: Add to cart
            - generic [ref=e675]:
              - heading [level=2] [ref=e676]: Rs. 2300
              - paragraph [ref=e677]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e678] [cursor=pointer]:
                - generic [ref=e679]: 
                - text: Add to cart
          - list [ref=e681]:
            - listitem [ref=e682]:
              - link [ref=e683]:
                - /url: /product_details/38
                - generic [ref=e684]: 
                - text: View Product
        - generic [ref=e686]:
          - generic [ref=e687]:
            - generic [ref=e688]:
              - img [ref=e689]
              - heading [level=2] [ref=e690]: Rs. 3000
              - paragraph [ref=e691]: Cotton Silk Hand Block Print Saree
              - generic [ref=e692] [cursor=pointer]:
                - generic [ref=e693]: 
                - text: Add to cart
            - generic [ref=e694]:
              - heading [level=2] [ref=e695]: Rs. 3000
              - paragraph [ref=e696]: Cotton Silk Hand Block Print Saree
              - generic [ref=e697] [cursor=pointer]:
                - generic [ref=e698]: 
                - text: Add to cart
          - list [ref=e700]:
            - listitem [ref=e701]:
              - link [ref=e702]:
                - /url: /product_details/39
                - generic [ref=e703]: 
                - text: View Product
        - generic [ref=e705]:
          - generic [ref=e706]:
            - generic [ref=e707]:
              - img [ref=e708]
              - heading [level=2] [ref=e709]: Rs. 3500
              - paragraph [ref=e710]: Rust Red Linen Saree
              - generic [ref=e711] [cursor=pointer]:
                - generic [ref=e712]: 
                - text: Add to cart
            - generic [ref=e713]:
              - heading [level=2] [ref=e714]: Rs. 3500
              - paragraph [ref=e715]: Rust Red Linen Saree
              - generic [ref=e716] [cursor=pointer]:
                - generic [ref=e717]: 
                - text: Add to cart
          - list [ref=e719]:
            - listitem [ref=e720]:
              - link [ref=e721]:
                - /url: /product_details/40
                - generic [ref=e722]: 
                - text: View Product
        - generic [ref=e724]:
          - generic [ref=e725]:
            - generic [ref=e726]:
              - img [ref=e727]
              - heading [level=2] [ref=e728]: Rs. 5000
              - paragraph [ref=e729]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e730] [cursor=pointer]:
                - generic [ref=e731]: 
                - text: Add to cart
            - generic [ref=e732]:
              - heading [level=2] [ref=e733]: Rs. 5000
              - paragraph [ref=e734]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e735] [cursor=pointer]:
                - generic [ref=e736]: 
                - text: Add to cart
          - list [ref=e738]:
            - listitem [ref=e739]:
              - link [ref=e740]:
                - /url: /product_details/41
                - generic [ref=e741]: 
                - text: View Product
        - generic [ref=e743]:
          - generic [ref=e744]:
            - generic [ref=e745]:
              - img [ref=e746]
              - heading [level=2] [ref=e747]: Rs. 1400
              - paragraph [ref=e748]: Lace Top For Women
              - generic [ref=e749] [cursor=pointer]:
                - generic [ref=e750]: 
                - text: Add to cart
            - generic [ref=e751]:
              - heading [level=2] [ref=e752]: Rs. 1400
              - paragraph [ref=e753]: Lace Top For Women
              - generic [ref=e754] [cursor=pointer]:
                - generic [ref=e755]: 
                - text: Add to cart
          - list [ref=e757]:
            - listitem [ref=e758]:
              - link [ref=e759]:
                - /url: /product_details/42
                - generic [ref=e760]: 
                - text: View Product
        - generic [ref=e762]:
          - generic [ref=e763]:
            - generic [ref=e764]:
              - img [ref=e765]
              - heading [level=2] [ref=e766]: Rs. 1389
              - paragraph [ref=e767]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e768] [cursor=pointer]:
                - generic [ref=e769]: 
                - text: Add to cart
            - generic [ref=e770]:
              - heading [level=2] [ref=e771]: Rs. 1389
              - paragraph [ref=e772]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e773] [cursor=pointer]:
                - generic [ref=e774]: 
                - text: Add to cart
          - list [ref=e776]:
            - listitem [ref=e777]:
              - link [ref=e778]:
                - /url: /product_details/43
                - generic [ref=e779]: 
                - text: View Product
      - generic [ref=e780]:
        - heading [level=2] [ref=e781]: recommended items
        - generic [ref=e782]:
          - generic [ref=e783]:
            - generic [ref=e787]:
              - img [ref=e788]
              - heading [level=2] [ref=e789]: Rs. 500
              - paragraph [ref=e790]: Blue Top
              - generic [ref=e791] [cursor=pointer]:
                - generic [ref=e792]: 
                - text: Add to cart
            - generic [ref=e796]:
              - img [ref=e797]
              - heading [level=2] [ref=e798]: Rs. 400
              - paragraph [ref=e799]: Men Tshirt
              - generic [ref=e800] [cursor=pointer]:
                - generic [ref=e801]: 
                - text: Add to cart
            - generic [ref=e805]:
              - img [ref=e806]
              - heading [level=2] [ref=e807]: Rs. 1000
              - paragraph [ref=e808]: Rs. 1000
              - generic [ref=e809] [cursor=pointer]:
                - generic [ref=e810]: 
                - text: Add to cart
            - text:   
          - link [ref=e811]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e812]: 
          - link [ref=e813]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e814]: 
  - insertion [ref=e816]
  - contentinfo [ref=e818]:
    - generic [ref=e823]:
      - heading [level=2] [ref=e824]: Subscription
      - generic [ref=e825]:
        - textbox [ref=e826]:
          - /placeholder: Your email address
        - button [ref=e827] [cursor=pointer]:
          - generic [ref=e828]: 
        - paragraph [ref=e829]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e833]: Copyright © 2021 All rights reserved
  - text: 
```

# Test source

```ts
  1  | import {test, expect} from '@playwright/test';
  2  | import ProductsPage from '../../pages/products';
  3  | 
  4  | test ("Navigate to products page", async ({page}) => {
  5  |     const products = new ProductsPage(page);
  6  |     await products.navigate();
  7  |     await expect(page).toHaveTitle('Automation Exercise');
  8  |     await products.productsButton.click();
  9  |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  10 | })
  11 | 
  12 | test ("Search for a product", async ({page}) => {
  13 |     const search = new ProductsPage(page);
  14 |     await search.navigate();
  15 |     await expect(page).toHaveTitle('Automation Exercise');
  16 |     await search.productsButton.click();
  17 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  18 |     await search.searchInput.fill('Top');
  19 |     await search.searchButton.click();
  20 |     await expect(page.locator('//h2[@class="title text-center"]')).toHaveText('Searched Products');
  21 | })
  22 | 
  23 | test ("View product details", async ({page}) => {
  24 |     const viewProduct = new ProductsPage(page);
  25 |     await viewProduct.navigate();
  26 |     await expect(page).toHaveTitle('Automation Exercise');
  27 |     await viewProduct.productsButton.click();
> 28 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
  29 |     await viewProduct.viewProductButton.click();
  30 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  31 | })
  32 | 
  33 | test ("Add to cart from product details page", async ({page}) => {
  34 |     test.setTimeout(80000);
  35 |     const viewProductAddToCart = new ProductsPage(page);
  36 |     await viewProductAddToCart.navigate();
  37 |     await expect(page).toHaveTitle('Automation Exercise');
  38 |     await viewProductAddToCart.productsButton.click();
  39 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  40 |     await viewProductAddToCart.viewProductButton.click();
  41 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  42 |     await viewProductAddToCart.viewProductAddToCart.click();
  43 | })
  44 | 
  45 | 
  46 | test ("Add to cart from products page", async ({page}) => {
  47 |     test.setTimeout(80000);
  48 |     const addToCart = new ProductsPage(page);
  49 |     await addToCart.navigate();
  50 |     await expect(page).toHaveTitle('Automation Exercise');
  51 |     await addToCart.productsButton.click();
  52 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  53 |     await addToCart.addToCartButton.click();
  54 | })
  55 | 
  56 | test ("Add a product to cart and checkout", async ({page}) => {
  57 |     test.setTimeout(80000);
  58 |     const products = new ProductsPage(page);
  59 |     await products.navigate();
  60 |     await expect(page).toHaveTitle('Automation Exercise');
  61 |     await products.productsButton.click();
  62 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  63 |     await products.addToCartButton.click();
  64 |     await page.locator("//div[contains(@class,'modal-content')]//a[@href='/view_cart']").click();
  65 |     await expect(page).toHaveTitle('Automation Exercise - Checkout');
  66 |     await products.checkoutButton.click();
  67 |     // await expect(page).toHaveTitle('Automation Exercise - Checkout');
  68 |     // await products.placeOrderButton.click();
  69 | 
  70 | })
  71 | 
  72 | test ("Delete a product from cart", async ({page}) => {
  73 |     const products = new ProductsPage(page);
  74 |     await products.navigate();
  75 |     await expect(page).toHaveTitle('Automation Exercise');
  76 |     await products.productsButton.click();
  77 |     await products.addToCartButton.click();
  78 |     await page.locator("//div[contains(@class,'modal-content')]//a[@href='/view_cart']").click();
  79 |     await expect(page).toHaveTitle('Automation Exercise - Checkout');
  80 |     await products.deleteCartItemButton.click();
  81 |     await expect(page.locator("//b[text()='Cart is empty!']")).toBeVisible();
  82 | })
  83 | 
  84 | test("Increase product quantity in view products page", async ({page}) => {
  85 |     test.setTimeout(80000);
  86 |     const products = new ProductsPage(page);
  87 |     await products.navigate();
  88 |     await expect(page).toHaveTitle('Automation Exercise');
  89 |     await products.productsButton.click();
  90 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  91 |     await products.viewProductButton.click();
  92 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  93 |     await products.addquantityInput.fill('2');
  94 |     await products.viewProductAddToCart.click();
  95 | 
  96 | })
```