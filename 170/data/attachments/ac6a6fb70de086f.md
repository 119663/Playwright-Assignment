# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Navigate to products page
- Location: tests/ui/products.spec.ts:4:5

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
          - link [ref=e17]:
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
            - generic [ref=f7e5]:
              - link [ref=f7e6] [cursor=pointer]:
                - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CW5cZnf8sa-P7NryS6cYP2L-C4ASzr4ayiwGv9JDf-hbu496HjA4QASD9tJ6VAWC7BqAB2ZKX4wLIAQmoAwHIA8sEqgSJAk_QBRKHTs9jRm1bYnT2BTyk6jzA7Z1HyWe-CAH4x-V16dxnBwLf-ZYPga3zQkmOWiBDVi8KK-BkswOBaegEzqkv9HvB4rMrZOaRV6iJ1kxXKs1kXncEAt0EWIrCcQ_lu1ewqWKzfHOPuq28C4nS0By6AZ6lIOpULIfeZKGtUoz_CrT2R_yL97lM91xseGbuARNUikrIbEkSaOKqxYBjV6XkJhTLzT616D2xqwg9v-SZqLEAWaTm8adY4Vc56ocvcVuDPbKySVdXN-PBWo_sRI75JWilysfs7X5j1oz8boD1kFEgozJeupKBLwLvQd7mE5HWmx-7sBtxjwPQiyAyx5vcmIu_aDUjR0XABJzRjI71BYgF7NvT_1egBi6AB4_t6JwBqAep67ECqAenzLECqAeo7bECqAemvhuoB8zOsQKoB_PRG6gHltgbqAeqm7ECqAeOzhuoB5PYG6gH8OAbqAfulrECqAevvrECqAef4bECqAem67ECqAfVyRuoB9m2sQKoB5oGqAf_nrECqAffn7ECqAf4wrECqAf7wrEC2AcA0ggzCIBhEAEYnwMyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOljQ-5v79euYA2ABsQmVBgxSfzm1_oAKAZgLAcgLAYAMAaoNAkdCyA0B6g0TCMnCnPv165gDFTxJ2gId2J8ATIgOCbgT5APYEwyIFAHQFQHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC5VkYLiIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMIo76c-_XrmAMVPEnaAh3YnwBMEAEYASAAEgJyCPD_BwE&num=1&cid=CAQSmQIAogo4daa4mgD01nUakfmeXwzzfE9xjTNbf1yR8N4fp3FPJgzS9HyP_7ziAojNujGjA0wSLfEYGT4fpWKOqIQJOgtTsuxl6gLxwO5pl_JDt-F539DpJJ5xDfiehKdyZ1Lgroq9ojNz_pyWMqXQ93dVlxSXI_QcVp9M7KMfkxY5kUVGZozAqPtv0vG-igijbhY_VVyj5enMun5khc361JPB4i-fwlGKZJ3JXc21tdTkZ3cKTTdjs5nlIGFMld3YWScbO3jTfXmB4-mFe21GV-gUx5fRnD5aSM7d5cL0KZGjmYYue3KwsmstspryNYicrMqKfUSg3pVTphZcQ5s8pxAcG5ye3ypfjuBxCyG49SnZptfQFDw-hHPU0BgB&sig=AOD64_19advPcNgtNO1p8vjPSnEgwNX1IQ&rf=1&nb=9&adurl=https://gettemplates.net/rd2/%3Fid%3D354345ZC1xdWVzdGlvbm5haXJl%26c%3DGT_Safari_UK_Display_InMarket%26cid%3D829840081336%26kw%3D%26target%3Dsegment_be_a_3867905597225824871%26source%3Dgoogle-d%26placement%3D203235207324_www.automationexercise.com%26targetid%3D%26gcmpid%3D(campaignid)%26gad_source%3D5%26gad_campaignid%3D23621594604
                - img [ref=f7e7]
              - generic [ref=f7e8]:
                - link "Free" [ref=f7e10] [cursor=pointer]:
                  - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CW5cZnf8sa-P7NryS6cYP2L-C4ASzr4ayiwGv9JDf-hbu496HjA4QASD9tJ6VAWC7BqAB2ZKX4wLIAQmoAwHIA8sEqgSJAk_QBRKHTs9jRm1bYnT2BTyk6jzA7Z1HyWe-CAH4x-V16dxnBwLf-ZYPga3zQkmOWiBDVi8KK-BkswOBaegEzqkv9HvB4rMrZOaRV6iJ1kxXKs1kXncEAt0EWIrCcQ_lu1ewqWKzfHOPuq28C4nS0By6AZ6lIOpULIfeZKGtUoz_CrT2R_yL97lM91xseGbuARNUikrIbEkSaOKqxYBjV6XkJhTLzT616D2xqwg9v-SZqLEAWaTm8adY4Vc56ocvcVuDPbKySVdXN-PBWo_sRI75JWilysfs7X5j1oz8boD1kFEgozJeupKBLwLvQd7mE5HWmx-7sBtxjwPQiyAyx5vcmIu_aDUjR0XABJzRjI71BYgF7NvT_1egBi6AB4_t6JwBqAep67ECqAenzLECqAeo7bECqAemvhuoB8zOsQKoB_PRG6gHltgbqAeqm7ECqAeOzhuoB5PYG6gH8OAbqAfulrECqAevvrECqAef4bECqAem67ECqAfVyRuoB9m2sQKoB5oGqAf_nrECqAffn7ECqAf4wrECqAf7wrEC2AcA0ggzCIBhEAEYnwMyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOljQ-5v79euYA2ABsQmVBgxSfzm1_oAKAZgLAcgLAYAMAaoNAkdCyA0B6g0TCMnCnPv165gDFTxJ2gId2J8ATIgOCbgT5APYEwyIFAHQFQHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC5VkYLiIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMIo76c-_XrmAMVPEnaAh3YnwBMEAEYASAAEgJyCPD_BwE&num=1&cid=CAQSmQIAogo4daa4mgD01nUakfmeXwzzfE9xjTNbf1yR8N4fp3FPJgzS9HyP_7ziAojNujGjA0wSLfEYGT4fpWKOqIQJOgtTsuxl6gLxwO5pl_JDt-F539DpJJ5xDfiehKdyZ1Lgroq9ojNz_pyWMqXQ93dVlxSXI_QcVp9M7KMfkxY5kUVGZozAqPtv0vG-igijbhY_VVyj5enMun5khc361JPB4i-fwlGKZJ3JXc21tdTkZ3cKTTdjs5nlIGFMld3YWScbO3jTfXmB4-mFe21GV-gUx5fRnD5aSM7d5cL0KZGjmYYue3KwsmstspryNYicrMqKfUSg3pVTphZcQ5s8pxAcG5ye3ypfjuBxCyG49SnZptfQFDw-hHPU0BgB&sig=AOD64_19advPcNgtNO1p8vjPSnEgwNX1IQ&rf=1&nb=0&adurl=https://gettemplates.net/rd2/%3Fid%3D354345ZC1xdWVzdGlvbm5haXJl%26c%3DGT_Safari_UK_Display_InMarket%26cid%3D829840081336%26kw%3D%26target%3Dsegment_be_a_3867905597225824871%26source%3Dgoogle-d%26placement%3D203235207324_www.automationexercise.com%26targetid%3D%26gcmpid%3D(campaignid)%26gad_source%3D5%26gad_campaignid%3D23621594604
                - link [ref=f7e11] [cursor=pointer]:
                  - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CW5cZnf8sa-P7NryS6cYP2L-C4ASzr4ayiwGv9JDf-hbu496HjA4QASD9tJ6VAWC7BqAB2ZKX4wLIAQmoAwHIA8sEqgSJAk_QBRKHTs9jRm1bYnT2BTyk6jzA7Z1HyWe-CAH4x-V16dxnBwLf-ZYPga3zQkmOWiBDVi8KK-BkswOBaegEzqkv9HvB4rMrZOaRV6iJ1kxXKs1kXncEAt0EWIrCcQ_lu1ewqWKzfHOPuq28C4nS0By6AZ6lIOpULIfeZKGtUoz_CrT2R_yL97lM91xseGbuARNUikrIbEkSaOKqxYBjV6XkJhTLzT616D2xqwg9v-SZqLEAWaTm8adY4Vc56ocvcVuDPbKySVdXN-PBWo_sRI75JWilysfs7X5j1oz8boD1kFEgozJeupKBLwLvQd7mE5HWmx-7sBtxjwPQiyAyx5vcmIu_aDUjR0XABJzRjI71BYgF7NvT_1egBi6AB4_t6JwBqAep67ECqAenzLECqAeo7bECqAemvhuoB8zOsQKoB_PRG6gHltgbqAeqm7ECqAeOzhuoB5PYG6gH8OAbqAfulrECqAevvrECqAef4bECqAem67ECqAfVyRuoB9m2sQKoB5oGqAf_nrECqAffn7ECqAf4wrECqAf7wrEC2AcA0ggzCIBhEAEYnwMyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOljQ-5v79euYA2ABsQmVBgxSfzm1_oAKAZgLAcgLAYAMAaoNAkdCyA0B6g0TCMnCnPv165gDFTxJ2gId2J8ATIgOCbgT5APYEwyIFAHQFQHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC5VkYLiIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMIo76c-_XrmAMVPEnaAh3YnwBMEAEYASAAEgJyCPD_BwE&num=1&cid=CAQSmQIAogo4daa4mgD01nUakfmeXwzzfE9xjTNbf1yR8N4fp3FPJgzS9HyP_7ziAojNujGjA0wSLfEYGT4fpWKOqIQJOgtTsuxl6gLxwO5pl_JDt-F539DpJJ5xDfiehKdyZ1Lgroq9ojNz_pyWMqXQ93dVlxSXI_QcVp9M7KMfkxY5kUVGZozAqPtv0vG-igijbhY_VVyj5enMun5khc361JPB4i-fwlGKZJ3JXc21tdTkZ3cKTTdjs5nlIGFMld3YWScbO3jTfXmB4-mFe21GV-gUx5fRnD5aSM7d5cL0KZGjmYYue3KwsmstspryNYicrMqKfUSg3pVTphZcQ5s8pxAcG5ye3ypfjuBxCyG49SnZptfQFDw-hHPU0BgB&sig=AOD64_19advPcNgtNO1p8vjPSnEgwNX1IQ&rf=1&nb=19&adurl=https://gettemplates.net/rd2/%3Fid%3D354345ZC1xdWVzdGlvbm5haXJl%26c%3DGT_Safari_UK_Display_InMarket%26cid%3D829840081336%26kw%3D%26target%3Dsegment_be_a_3867905597225824871%26source%3Dgoogle-d%26placement%3D203235207324_www.automationexercise.com%26targetid%3D%26gcmpid%3D(campaignid)%26gad_source%3D5%26gad_campaignid%3D23621594604
                  - img [ref=f7e12]
                - link "Start Now!" [ref=f7e14] [cursor=pointer]:
                  - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CW5cZnf8sa-P7NryS6cYP2L-C4ASzr4ayiwGv9JDf-hbu496HjA4QASD9tJ6VAWC7BqAB2ZKX4wLIAQmoAwHIA8sEqgSJAk_QBRKHTs9jRm1bYnT2BTyk6jzA7Z1HyWe-CAH4x-V16dxnBwLf-ZYPga3zQkmOWiBDVi8KK-BkswOBaegEzqkv9HvB4rMrZOaRV6iJ1kxXKs1kXncEAt0EWIrCcQ_lu1ewqWKzfHOPuq28C4nS0By6AZ6lIOpULIfeZKGtUoz_CrT2R_yL97lM91xseGbuARNUikrIbEkSaOKqxYBjV6XkJhTLzT616D2xqwg9v-SZqLEAWaTm8adY4Vc56ocvcVuDPbKySVdXN-PBWo_sRI75JWilysfs7X5j1oz8boD1kFEgozJeupKBLwLvQd7mE5HWmx-7sBtxjwPQiyAyx5vcmIu_aDUjR0XABJzRjI71BYgF7NvT_1egBi6AB4_t6JwBqAep67ECqAenzLECqAeo7bECqAemvhuoB8zOsQKoB_PRG6gHltgbqAeqm7ECqAeOzhuoB5PYG6gH8OAbqAfulrECqAevvrECqAef4bECqAem67ECqAfVyRuoB9m2sQKoB5oGqAf_nrECqAffn7ECqAf4wrECqAf7wrEC2AcA0ggzCIBhEAEYnwMyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOljQ-5v79euYA2ABsQmVBgxSfzm1_oAKAZgLAcgLAYAMAaoNAkdCyA0B6g0TCMnCnPv165gDFTxJ2gId2J8ATIgOCbgT5APYEwyIFAHQFQHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC5VkYLiIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMIo76c-_XrmAMVPEnaAh3YnwBMEAEYASAAEgJyCPD_BwE&num=1&cid=CAQSmQIAogo4daa4mgD01nUakfmeXwzzfE9xjTNbf1yR8N4fp3FPJgzS9HyP_7ziAojNujGjA0wSLfEYGT4fpWKOqIQJOgtTsuxl6gLxwO5pl_JDt-F539DpJJ5xDfiehKdyZ1Lgroq9ojNz_pyWMqXQ93dVlxSXI_QcVp9M7KMfkxY5kUVGZozAqPtv0vG-igijbhY_VVyj5enMun5khc361JPB4i-fwlGKZJ3JXc21tdTkZ3cKTTdjs5nlIGFMld3YWScbO3jTfXmB4-mFe21GV-gUx5fRnD5aSM7d5cL0KZGjmYYue3KwsmstspryNYicrMqKfUSg3pVTphZcQ5s8pxAcG5ye3ypfjuBxCyG49SnZptfQFDw-hHPU0BgB&sig=AOD64_19advPcNgtNO1p8vjPSnEgwNX1IQ&rf=1&nb=7&adurl=https://gettemplates.net/rd2/%3Fid%3D354345ZC1xdWVzdGlvbm5haXJl%26c%3DGT_Safari_UK_Display_InMarket%26cid%3D829840081336%26kw%3D%26target%3Dsegment_be_a_3867905597225824871%26source%3Dgoogle-d%26placement%3D203235207324_www.automationexercise.com%26targetid%3D%26gcmpid%3D(campaignid)%26gad_source%3D5%26gad_campaignid%3D23621594604
                - link [ref=f7e15] [cursor=pointer]:
                  - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CW5cZnf8sa-P7NryS6cYP2L-C4ASzr4ayiwGv9JDf-hbu496HjA4QASD9tJ6VAWC7BqAB2ZKX4wLIAQmoAwHIA8sEqgSJAk_QBRKHTs9jRm1bYnT2BTyk6jzA7Z1HyWe-CAH4x-V16dxnBwLf-ZYPga3zQkmOWiBDVi8KK-BkswOBaegEzqkv9HvB4rMrZOaRV6iJ1kxXKs1kXncEAt0EWIrCcQ_lu1ewqWKzfHOPuq28C4nS0By6AZ6lIOpULIfeZKGtUoz_CrT2R_yL97lM91xseGbuARNUikrIbEkSaOKqxYBjV6XkJhTLzT616D2xqwg9v-SZqLEAWaTm8adY4Vc56ocvcVuDPbKySVdXN-PBWo_sRI75JWilysfs7X5j1oz8boD1kFEgozJeupKBLwLvQd7mE5HWmx-7sBtxjwPQiyAyx5vcmIu_aDUjR0XABJzRjI71BYgF7NvT_1egBi6AB4_t6JwBqAep67ECqAenzLECqAeo7bECqAemvhuoB8zOsQKoB_PRG6gHltgbqAeqm7ECqAeOzhuoB5PYG6gH8OAbqAfulrECqAevvrECqAef4bECqAem67ECqAfVyRuoB9m2sQKoB5oGqAf_nrECqAffn7ECqAf4wrECqAf7wrEC2AcA0ggzCIBhEAEYnwMyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOljQ-5v79euYA2ABsQmVBgxSfzm1_oAKAZgLAcgLAYAMAaoNAkdCyA0B6g0TCMnCnPv165gDFTxJ2gId2J8ATIgOCbgT5APYEwyIFAHQFQHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC5VkYLiIBANAYAegYAbIZATfCGQIIAQ&gclid=EAIaIQobChMIo76c-_XrmAMVPEnaAh3YnwBMEAEYASAAEgJyCPD_BwE&num=1&cid=CAQSmQIAogo4daa4mgD01nUakfmeXwzzfE9xjTNbf1yR8N4fp3FPJgzS9HyP_7ziAojNujGjA0wSLfEYGT4fpWKOqIQJOgtTsuxl6gLxwO5pl_JDt-F539DpJJ5xDfiehKdyZ1Lgroq9ojNz_pyWMqXQ93dVlxSXI_QcVp9M7KMfkxY5kUVGZozAqPtv0vG-igijbhY_VVyj5enMun5khc361JPB4i-fwlGKZJ3JXc21tdTkZ3cKTTdjs5nlIGFMld3YWScbO3jTfXmB4-mFe21GV-gUx5fRnD5aSM7d5cL0KZGjmYYue3KwsmstspryNYicrMqKfUSg3pVTphZcQ5s8pxAcG5ye3ypfjuBxCyG49SnZptfQFDw-hHPU0BgB&sig=AOD64_19advPcNgtNO1p8vjPSnEgwNX1IQ&rf=1&nb=8&adurl=https://gettemplates.net/rd2/%3Fid%3D354345ZC1xdWVzdGlvbm5haXJl%26c%3DGT_Safari_UK_Display_InMarket%26cid%3D829840081336%26kw%3D%26target%3Dsegment_be_a_3867905597225824871%26source%3Dgoogle-d%26placement%3D203235207324_www.automationexercise.com%26targetid%3D%26gcmpid%3D(campaignid)%26gad_source%3D5%26gad_campaignid%3D23621594604
                  - img [ref=f7e17]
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
                  - text: T-Shirt e-commerce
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
              - paragraph [ref=e191]:
                - text: Stylish Dress
                - link [ref=e192] [cursor=pointer]:
                  - img [ref=e194]
                  - text: Dress e-commerce
              - generic [ref=e196] [cursor=pointer]:
                - generic [ref=e197]: 
                - text: Add to cart
            - generic [ref=e198]:
              - heading [level=2] [ref=e199]: Rs. 1500
              - paragraph [ref=e200]: Stylish Dress
              - generic [ref=e201] [cursor=pointer]:
                - generic [ref=e202]: 
                - text: Add to cart
          - list [ref=e204]:
            - listitem [ref=e205]:
              - link [ref=e206]:
                - /url: /product_details/4
                - generic [ref=e207]: 
                - text: View Product
        - generic [ref=e209]:
          - generic [ref=e210]:
            - generic [ref=e211]:
              - img [ref=e212]
              - heading [level=2] [ref=e213]: Rs. 600
              - paragraph [ref=e214]: Winter Top
              - generic [ref=e215] [cursor=pointer]:
                - generic [ref=e216]: 
                - text: Add to cart
            - generic [ref=e217]:
              - heading [level=2] [ref=e218]: Rs. 600
              - paragraph [ref=e219]: Winter Top
              - generic [ref=e220] [cursor=pointer]:
                - generic [ref=e221]: 
                - text: Add to cart
          - list [ref=e223]:
            - listitem [ref=e224]:
              - link [ref=e225]:
                - /url: /product_details/5
                - generic [ref=e226]: 
                - text: View Product
        - generic [ref=e228]:
          - generic [ref=e229]:
            - generic [ref=e230]:
              - img [ref=e231]
              - heading [level=2] [ref=e232]: Rs. 400
              - paragraph [ref=e233]: Summer White Top
              - generic [ref=e234] [cursor=pointer]:
                - generic [ref=e235]: 
                - text: Add to cart
            - generic [ref=e236]:
              - heading [level=2] [ref=e237]: Rs. 400
              - paragraph [ref=e238]: Summer White Top
              - generic [ref=e239] [cursor=pointer]:
                - generic [ref=e240]: 
                - text: Add to cart
          - list [ref=e242]:
            - listitem [ref=e243]:
              - link [ref=e244]:
                - /url: /product_details/6
                - generic [ref=e245]: 
                - text: View Product
        - generic [ref=e247]:
          - generic [ref=e248]:
            - generic [ref=e249]:
              - img [ref=e250]
              - heading [level=2] [ref=e251]: Rs. 1000
              - paragraph [ref=e252]: Madame Top For Women
              - generic [ref=e253] [cursor=pointer]:
                - generic [ref=e254]: 
                - text: Add to cart
            - generic [ref=e255]:
              - heading [level=2] [ref=e256]: Rs. 1000
              - paragraph [ref=e257]: Madame Top For Women
              - generic [ref=e258] [cursor=pointer]:
                - generic [ref=e259]: 
                - text: Add to cart
          - list [ref=e261]:
            - listitem [ref=e262]:
              - link [ref=e263]:
                - /url: /product_details/7
                - generic [ref=e264]: 
                - text: View Product
        - generic [ref=e266]:
          - generic [ref=e267]:
            - generic [ref=e268]:
              - img [ref=e269]
              - heading [level=2] [ref=e270]: Rs. 700
              - paragraph [ref=e271]: Fancy Green Top
              - generic [ref=e272] [cursor=pointer]:
                - generic [ref=e273]: 
                - text: Add to cart
            - generic [ref=e274]:
              - heading [level=2] [ref=e275]: Rs. 700
              - paragraph [ref=e276]: Fancy Green Top
              - generic [ref=e277] [cursor=pointer]:
                - generic [ref=e278]: 
                - text: Add to cart
          - list [ref=e280]:
            - listitem [ref=e281]:
              - link [ref=e282]:
                - /url: /product_details/8
                - generic [ref=e283]: 
                - text: View Product
        - generic [ref=e285]:
          - generic [ref=e286]:
            - generic [ref=e287]:
              - img [ref=e288]
              - heading [level=2] [ref=e289]: Rs. 499
              - paragraph [ref=e290]: Sleeves Printed Top - White
              - generic [ref=e291] [cursor=pointer]:
                - generic [ref=e292]: 
                - text: Add to cart
            - generic [ref=e293]:
              - heading [level=2] [ref=e294]: Rs. 499
              - paragraph [ref=e295]: Sleeves Printed Top - White
              - generic [ref=e296] [cursor=pointer]:
                - generic [ref=e297]: 
                - text: Add to cart
          - list [ref=e299]:
            - listitem [ref=e300]:
              - link [ref=e301]:
                - /url: /product_details/11
                - generic [ref=e302]: 
                - text: View Product
        - generic [ref=e304]:
          - generic [ref=e305]:
            - generic [ref=e306]:
              - img [ref=e307]
              - heading [level=2] [ref=e308]: Rs. 359
              - paragraph [ref=e309]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e310] [cursor=pointer]:
                - generic [ref=e311]: 
                - text: Add to cart
            - generic [ref=e312]:
              - heading [level=2] [ref=e313]: Rs. 359
              - paragraph [ref=e314]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e315] [cursor=pointer]:
                - generic [ref=e316]: 
                - text: Add to cart
          - list [ref=e318]:
            - listitem [ref=e319]:
              - link [ref=e320]:
                - /url: /product_details/12
                - generic [ref=e321]: 
                - text: View Product
        - generic [ref=e323]:
          - generic [ref=e324]:
            - generic [ref=e325]:
              - img [ref=e326]
              - heading [level=2] [ref=e327]: Rs. 278
              - paragraph [ref=e328]: Frozen Tops For Kids
              - generic [ref=e329] [cursor=pointer]:
                - generic [ref=e330]: 
                - text: Add to cart
            - generic [ref=e331]:
              - heading [level=2] [ref=e332]: Rs. 278
              - paragraph [ref=e333]: Frozen Tops For Kids
              - generic [ref=e334] [cursor=pointer]:
                - generic [ref=e335]: 
                - text: Add to cart
          - list [ref=e337]:
            - listitem [ref=e338]:
              - link [ref=e339]:
                - /url: /product_details/13
                - generic [ref=e340]: 
                - text: View Product
        - generic [ref=e342]:
          - generic [ref=e343]:
            - generic [ref=e344]:
              - img [ref=e345]
              - heading [level=2] [ref=e346]: Rs. 679
              - paragraph [ref=e347]: Full Sleeves Top Cherry - Pink
              - generic [ref=e348] [cursor=pointer]:
                - generic [ref=e349]: 
                - text: Add to cart
            - generic [ref=e350]:
              - heading [level=2] [ref=e351]: Rs. 679
              - paragraph [ref=e352]: Full Sleeves Top Cherry - Pink
              - generic [ref=e353] [cursor=pointer]:
                - generic [ref=e354]: 
                - text: Add to cart
          - list [ref=e356]:
            - listitem [ref=e357]:
              - link [ref=e358]:
                - /url: /product_details/14
                - generic [ref=e359]: 
                - text: View Product
        - generic [ref=e361]:
          - generic [ref=e362]:
            - generic [ref=e363]:
              - img [ref=e364]
              - heading [level=2] [ref=e365]: Rs. 315
              - paragraph [ref=e366]: Printed Off Shoulder Top - White
              - generic [ref=e367] [cursor=pointer]:
                - generic [ref=e368]: 
                - text: Add to cart
            - generic [ref=e369]:
              - heading [level=2] [ref=e370]: Rs. 315
              - paragraph [ref=e371]: Printed Off Shoulder Top - White
              - generic [ref=e372] [cursor=pointer]:
                - generic [ref=e373]: 
                - text: Add to cart
          - list [ref=e375]:
            - listitem [ref=e376]:
              - link [ref=e377]:
                - /url: /product_details/15
                - generic [ref=e378]: 
                - text: View Product
        - generic [ref=e380]:
          - generic [ref=e381]:
            - generic [ref=e382]:
              - img [ref=e383]
              - heading [level=2] [ref=e384]: Rs. 478
              - paragraph [ref=e385]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e386] [cursor=pointer]:
                - generic [ref=e387]: 
                - text: Add to cart
            - generic [ref=e388]:
              - heading [level=2] [ref=e389]: Rs. 478
              - paragraph [ref=e390]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e391] [cursor=pointer]:
                - generic [ref=e392]: 
                - text: Add to cart
          - list [ref=e394]:
            - listitem [ref=e395]:
              - link [ref=e396]:
                - /url: /product_details/16
                - generic [ref=e397]: 
                - text: View Product
        - generic [ref=e399]:
          - generic [ref=e400]:
            - generic [ref=e401]:
              - img [ref=e402]
              - heading [level=2] [ref=e403]: Rs. 1200
              - paragraph [ref=e404]:
                - text: Little Girls Mr. Panda Shirt
                - link [ref=e405] [cursor=pointer]:
                  - img [ref=e407]
                  - text: Shirt e-commerce
              - generic [ref=e409] [cursor=pointer]:
                - generic [ref=e410]: 
                - text: Add to cart
            - generic [ref=e411]:
              - heading [level=2] [ref=e412]: Rs. 1200
              - paragraph [ref=e413]: Little Girls Mr. Panda Shirt
              - generic [ref=e414] [cursor=pointer]:
                - generic [ref=e415]: 
                - text: Add to cart
          - list [ref=e417]:
            - listitem [ref=e418]:
              - link [ref=e419]:
                - /url: /product_details/18
                - generic [ref=e420]: 
                - text: View Product
        - generic [ref=e422]:
          - generic [ref=e423]:
            - generic [ref=e424]:
              - img [ref=e425]
              - heading [level=2] [ref=e426]: Rs. 1050
              - paragraph [ref=e427]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e428] [cursor=pointer]:
                - generic [ref=e429]: 
                - text: Add to cart
            - generic [ref=e430]:
              - heading [level=2] [ref=e431]: Rs. 1050
              - paragraph [ref=e432]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e433] [cursor=pointer]:
                - generic [ref=e434]: 
                - text: Add to cart
          - list [ref=e436]:
            - listitem [ref=e437]:
              - link [ref=e438]:
                - /url: /product_details/19
                - generic [ref=e439]: 
                - text: View Product
        - generic [ref=e441]:
          - generic [ref=e442]:
            - generic [ref=e443]:
              - img [ref=e444]
              - heading [level=2] [ref=e445]: Rs. 1190
              - paragraph [ref=e446]:
                - text: Cotton Mull Embroidered Dress
                - link [ref=e447] [cursor=pointer]:
                  - img [ref=e449]
                  - text: Dress e-commerce
              - generic [ref=e451] [cursor=pointer]:
                - generic [ref=e452]: 
                - text: Add to cart
            - generic [ref=e453]:
              - heading [level=2] [ref=e454]: Rs. 1190
              - paragraph [ref=e455]: Cotton Mull Embroidered Dress
              - generic [ref=e456] [cursor=pointer]:
                - generic [ref=e457]: 
                - text: Add to cart
          - list [ref=e459]:
            - listitem [ref=e460]:
              - link [ref=e461]:
                - /url: /product_details/20
                - generic [ref=e462]: 
                - text: View Product
        - generic [ref=e464]:
          - generic [ref=e465]:
            - generic [ref=e466]:
              - img [ref=e467]
              - heading [level=2] [ref=e468]: Rs. 1530
              - paragraph [ref=e469]: Blue Cotton Indie Mickey Dress
              - generic [ref=e470] [cursor=pointer]:
                - generic [ref=e471]: 
                - text: Add to cart
            - generic [ref=e472]:
              - heading [level=2] [ref=e473]: Rs. 1530
              - paragraph [ref=e474]: Blue Cotton Indie Mickey Dress
              - generic [ref=e475] [cursor=pointer]:
                - generic [ref=e476]: 
                - text: Add to cart
          - list [ref=e478]:
            - listitem [ref=e479]:
              - link [ref=e480]:
                - /url: /product_details/21
                - generic [ref=e481]: 
                - text: View Product
        - generic [ref=e483]:
          - generic [ref=e484]:
            - generic [ref=e485]:
              - img [ref=e486]
              - heading [level=2] [ref=e487]: Rs. 1600
              - paragraph [ref=e488]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e489] [cursor=pointer]:
                - generic [ref=e490]: 
                - text: Add to cart
            - generic [ref=e491]:
              - heading [level=2] [ref=e492]: Rs. 1600
              - paragraph [ref=e493]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e494] [cursor=pointer]:
                - generic [ref=e495]: 
                - text: Add to cart
          - list [ref=e497]:
            - listitem [ref=e498]:
              - link [ref=e499]:
                - /url: /product_details/22
                - generic [ref=e500]: 
                - text: View Product
        - generic [ref=e502]:
          - generic [ref=e503]:
            - generic [ref=e504]:
              - img [ref=e505]
              - heading [level=2] [ref=e506]: Rs. 1100
              - paragraph [ref=e507]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e508] [cursor=pointer]:
                - generic [ref=e509]: 
                - text: Add to cart
            - generic [ref=e510]:
              - heading [level=2] [ref=e511]: Rs. 1100
              - paragraph [ref=e512]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e513] [cursor=pointer]:
                - generic [ref=e514]: 
                - text: Add to cart
          - list [ref=e516]:
            - listitem [ref=e517]:
              - link [ref=e518]:
                - /url: /product_details/23
                - generic [ref=e519]: 
                - text: View Product
        - generic [ref=e521]:
          - generic [ref=e522]:
            - generic [ref=e523]:
              - img [ref=e524]
              - heading [level=2] [ref=e525]: Rs. 849
              - paragraph [ref=e526]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e527] [cursor=pointer]:
                - generic [ref=e528]: 
                - text: Add to cart
            - generic [ref=e529]:
              - heading [level=2] [ref=e530]: Rs. 849
              - paragraph [ref=e531]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e532] [cursor=pointer]:
                - generic [ref=e533]: 
                - text: Add to cart
          - list [ref=e535]:
            - listitem [ref=e536]:
              - link [ref=e537]:
                - /url: /product_details/24
                - generic [ref=e538]: 
                - text: View Product
        - generic [ref=e540]:
          - generic [ref=e541]:
            - generic [ref=e542]:
              - img [ref=e543]
              - heading [level=2] [ref=e544]: Rs. 1299
              - paragraph [ref=e545]:
                - text: Pure Cotton V-Neck
                - link [ref=e546] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e547]
                  - text: T-Shirt
              - generic [ref=e549] [cursor=pointer]:
                - generic [ref=e550]: 
                - text: Add to cart
            - generic [ref=e551]:
              - heading [level=2] [ref=e552]: Rs. 1299
              - paragraph [ref=e553]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e554] [cursor=pointer]:
                - generic [ref=e555]: 
                - text: Add to cart
          - list [ref=e557]:
            - listitem [ref=e558]:
              - link [ref=e559]:
                - /url: /product_details/28
                - generic [ref=e560]: 
                - text: View Product
        - generic [ref=e562]:
          - generic [ref=e563]:
            - generic [ref=e564]:
              - img [ref=e565]
              - heading [level=2] [ref=e566]: Rs. 1000
              - paragraph [ref=e567]: Green Side Placket Detail T-Shirt
              - generic [ref=e568] [cursor=pointer]:
                - generic [ref=e569]: 
                - text: Add to cart
            - generic [ref=e570]:
              - heading [level=2] [ref=e571]: Rs. 1000
              - paragraph [ref=e572]: Green Side Placket Detail T-Shirt
              - generic [ref=e573] [cursor=pointer]:
                - generic [ref=e574]: 
                - text: Add to cart
          - list [ref=e576]:
            - listitem [ref=e577]:
              - link [ref=e578]:
                - /url: /product_details/29
                - generic [ref=e579]: 
                - text: View Product
        - generic [ref=e581]:
          - generic [ref=e582]:
            - generic [ref=e583]:
              - img [ref=e584]
              - heading [level=2] [ref=e585]: Rs. 1500
              - paragraph [ref=e586]:
                - text: Premium Polo
                - link [ref=e587] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e588]
                  - text: T-Shirts
              - generic [ref=e590] [cursor=pointer]:
                - generic [ref=e591]: 
                - text: Add to cart
            - generic [ref=e592]:
              - heading [level=2] [ref=e593]: Rs. 1500
              - paragraph [ref=e594]: Premium Polo T-Shirts
              - generic [ref=e595] [cursor=pointer]:
                - generic [ref=e596]: 
                - text: Add to cart
          - list [ref=e598]:
            - listitem [ref=e599]:
              - link [ref=e600]:
                - /url: /product_details/30
                - generic [ref=e601]: 
                - text: View Product
        - generic [ref=e603]:
          - generic [ref=e604]:
            - generic [ref=e605]:
              - img [ref=e606]
              - heading [level=2] [ref=e607]: Rs. 850
              - paragraph [ref=e608]: Pure Cotton Neon Green Tshirt
              - generic [ref=e609] [cursor=pointer]:
                - generic [ref=e610]: 
                - text: Add to cart
            - generic [ref=e611]:
              - heading [level=2] [ref=e612]: Rs. 850
              - paragraph [ref=e613]: Pure Cotton Neon Green Tshirt
              - generic [ref=e614] [cursor=pointer]:
                - generic [ref=e615]: 
                - text: Add to cart
          - list [ref=e617]:
            - listitem [ref=e618]:
              - link [ref=e619]:
                - /url: /product_details/31
                - generic [ref=e620]: 
                - text: View Product
        - generic [ref=e622]:
          - generic [ref=e623]:
            - generic [ref=e624]:
              - img [ref=e625]
              - heading [level=2] [ref=e626]: Rs. 799
              - paragraph [ref=e627]: Soft Stretch Jeans
              - generic [ref=e628] [cursor=pointer]:
                - generic [ref=e629]: 
                - text: Add to cart
            - generic [ref=e630]:
              - heading [level=2] [ref=e631]: Rs. 799
              - paragraph [ref=e632]: Soft Stretch Jeans
              - generic [ref=e633] [cursor=pointer]:
                - generic [ref=e634]: 
                - text: Add to cart
          - list [ref=e636]:
            - listitem [ref=e637]:
              - link [ref=e638]:
                - /url: /product_details/33
                - generic [ref=e639]: 
                - text: View Product
        - generic [ref=e641]:
          - generic [ref=e642]:
            - generic [ref=e643]:
              - img [ref=e644]
              - heading [level=2] [ref=e645]: Rs. 1200
              - paragraph [ref=e646]: Regular Fit Straight Jeans
              - generic [ref=e647] [cursor=pointer]:
                - generic [ref=e648]: 
                - text: Add to cart
            - generic [ref=e649]:
              - heading [level=2] [ref=e650]: Rs. 1200
              - paragraph [ref=e651]: Regular Fit Straight Jeans
              - generic [ref=e652] [cursor=pointer]:
                - generic [ref=e653]: 
                - text: Add to cart
          - list [ref=e655]:
            - listitem [ref=e656]:
              - link [ref=e657]:
                - /url: /product_details/35
                - generic [ref=e658]: 
                - text: View Product
        - generic [ref=e660]:
          - generic [ref=e661]:
            - generic [ref=e662]:
              - img [ref=e663]
              - heading [level=2] [ref=e664]: Rs. 1400
              - paragraph [ref=e665]: Grunt Blue Slim Fit Jeans
              - generic [ref=e666] [cursor=pointer]:
                - generic [ref=e667]: 
                - text: Add to cart
            - generic [ref=e668]:
              - heading [level=2] [ref=e669]: Rs. 1400
              - paragraph [ref=e670]: Grunt Blue Slim Fit Jeans
              - generic [ref=e671] [cursor=pointer]:
                - generic [ref=e672]: 
                - text: Add to cart
          - list [ref=e674]:
            - listitem [ref=e675]:
              - link [ref=e676]:
                - /url: /product_details/37
                - generic [ref=e677]: 
                - text: View Product
        - generic [ref=e679]:
          - generic [ref=e680]:
            - generic [ref=e681]:
              - img [ref=e682]
              - heading [level=2] [ref=e683]: Rs. 2300
              - paragraph [ref=e684]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e685] [cursor=pointer]:
                - generic [ref=e686]: 
                - text: Add to cart
            - generic [ref=e687]:
              - heading [level=2] [ref=e688]: Rs. 2300
              - paragraph [ref=e689]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e690] [cursor=pointer]:
                - generic [ref=e691]: 
                - text: Add to cart
          - list [ref=e693]:
            - listitem [ref=e694]:
              - link [ref=e695]:
                - /url: /product_details/38
                - generic [ref=e696]: 
                - text: View Product
        - generic [ref=e698]:
          - generic [ref=e699]:
            - generic [ref=e700]:
              - img [ref=e701]
              - heading [level=2] [ref=e702]: Rs. 3000
              - paragraph [ref=e703]: Cotton Silk Hand Block Print Saree
              - generic [ref=e704] [cursor=pointer]:
                - generic [ref=e705]: 
                - text: Add to cart
            - generic [ref=e706]:
              - heading [level=2] [ref=e707]: Rs. 3000
              - paragraph [ref=e708]: Cotton Silk Hand Block Print Saree
              - generic [ref=e709] [cursor=pointer]:
                - generic [ref=e710]: 
                - text: Add to cart
          - list [ref=e712]:
            - listitem [ref=e713]:
              - link [ref=e714]:
                - /url: /product_details/39
                - generic [ref=e715]: 
                - text: View Product
        - generic [ref=e717]:
          - generic [ref=e718]:
            - generic [ref=e719]:
              - img [ref=e720]
              - heading [level=2] [ref=e721]: Rs. 3500
              - paragraph [ref=e722]: Rust Red Linen Saree
              - generic [ref=e723] [cursor=pointer]:
                - generic [ref=e724]: 
                - text: Add to cart
            - generic [ref=e725]:
              - heading [level=2] [ref=e726]: Rs. 3500
              - paragraph [ref=e727]: Rust Red Linen Saree
              - generic [ref=e728] [cursor=pointer]:
                - generic [ref=e729]: 
                - text: Add to cart
          - list [ref=e731]:
            - listitem [ref=e732]:
              - link [ref=e733]:
                - /url: /product_details/40
                - generic [ref=e734]: 
                - text: View Product
        - generic [ref=e736]:
          - generic [ref=e737]:
            - generic [ref=e738]:
              - img [ref=e739]
              - heading [level=2] [ref=e740]: Rs. 5000
              - paragraph [ref=e741]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e742] [cursor=pointer]:
                - generic [ref=e743]: 
                - text: Add to cart
            - generic [ref=e744]:
              - heading [level=2] [ref=e745]: Rs. 5000
              - paragraph [ref=e746]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e747] [cursor=pointer]:
                - generic [ref=e748]: 
                - text: Add to cart
          - list [ref=e750]:
            - listitem [ref=e751]:
              - link [ref=e752]:
                - /url: /product_details/41
                - generic [ref=e753]: 
                - text: View Product
        - generic [ref=e755]:
          - generic [ref=e756]:
            - generic [ref=e757]:
              - img [ref=e758]
              - heading [level=2] [ref=e759]: Rs. 1400
              - paragraph [ref=e760]: Lace Top For Women
              - generic [ref=e761] [cursor=pointer]:
                - generic [ref=e762]: 
                - text: Add to cart
            - generic [ref=e763]:
              - heading [level=2] [ref=e764]: Rs. 1400
              - paragraph [ref=e765]: Lace Top For Women
              - generic [ref=e766] [cursor=pointer]:
                - generic [ref=e767]: 
                - text: Add to cart
          - list [ref=e769]:
            - listitem [ref=e770]:
              - link [ref=e771]:
                - /url: /product_details/42
                - generic [ref=e772]: 
                - text: View Product
        - generic [ref=e774]:
          - generic [ref=e775]:
            - generic [ref=e776]:
              - img [ref=e777]
              - heading [level=2] [ref=e778]: Rs. 1389
              - paragraph [ref=e779]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e780] [cursor=pointer]:
                - generic [ref=e781]: 
                - text: Add to cart
            - generic [ref=e782]:
              - heading [level=2] [ref=e783]: Rs. 1389
              - paragraph [ref=e784]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e785] [cursor=pointer]:
                - generic [ref=e786]: 
                - text: Add to cart
          - list [ref=e788]:
            - listitem [ref=e789]:
              - link [ref=e790]:
                - /url: /product_details/43
                - generic [ref=e791]: 
                - text: View Product
      - generic [ref=e792]:
        - heading [level=2] [ref=e793]: recommended items
        - generic [ref=e794]:
          - generic [ref=e795]:
            - generic [ref=e799]:
              - img [ref=e800]
              - heading [level=2] [ref=e801]: Rs. 500
              - paragraph [ref=e802]: Blue Top
              - generic [ref=e803] [cursor=pointer]:
                - generic [ref=e804]: 
                - text: Add to cart
            - generic [ref=e808]:
              - img [ref=e809]
              - heading [level=2] [ref=e810]: Rs. 400
              - paragraph [ref=e811]: Men Tshirt
              - generic [ref=e812] [cursor=pointer]:
                - generic [ref=e813]: 
                - text: Add to cart
            - generic [ref=e817]:
              - img [ref=e818]
              - heading [level=2] [ref=e819]: Rs. 1000
              - paragraph [ref=e820]: Rs. 1000
              - generic [ref=e821] [cursor=pointer]:
                - generic [ref=e822]: 
                - text: Add to cart
            - text:   
          - link [ref=e823]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e824]: 
          - link [ref=e825]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e826]: 
  - insertion [ref=e828]
  - contentinfo [ref=e830]:
    - generic [ref=e835]:
      - heading [level=2] [ref=e836]: Subscription
      - generic [ref=e837]:
        - textbox [ref=e838]:
          - /placeholder: Your email address
        - button [ref=e839] [cursor=pointer]:
          - generic [ref=e840]: 
        - paragraph [ref=e841]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e845]: Copyright © 2021 All rights reserved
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
> 9  |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
  28 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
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