# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Increase product quantity in view products page
- Location: tests/ui/products.spec.ts:84:5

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
  - generic [ref=e62]:
    - generic [ref=e63]:
      - generic [ref=e65]:
        - heading [level=2] [ref=e66]: Category
        - generic [ref=e67]:
          - heading [level=4] [ref=e70]:
            - link [ref=e71]:
              - /url: "#Women"
              - generic [ref=e73]: 
              - text: Women
          - generic [ref=e75]:
            - insertion [ref=e77]:
              - iframe [ref=e79]:
                - generic [active] [ref=f7e1]:
                  - generic [ref=f7e3]:
                    - link:
                      - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CezTasP8aa7LHNaeLrr4Pp66fwQL9koywiwH67K2CmhaPqeaSjw4QASD9tJ6VAWC7BqABgd-i5ULIAQKoAwHIA8kEqgSPAk_Q2r2v2KlJTnNkFREsFuwP0R--k5Ada2ocUYPMRyrCDryarfK0CEbX4hhKDV9sDgG_DZAH74posIqyYKT1uoSVwtMAOS2xZunO3mjjiwwlwWWaYj2cg0_w26HIkZf5TzVHmmq6UTtCtfFCQxjknFex9O-mPtw9Zuju68ervjR4fAlriRWTOOBeBtfNegskdXwjw3nnQIlzhAIKLlv8KHfe5uY-UBvQoVTbc6WKRG2iCO1A4TTXBRiFKTkZFQ5_ypfzmt_bE_O4eL_7RubcJXqUFoORKwgvwadPCoT9jQZSWs7q_mH3vJbiDj_F_jJP8CaNwUC5IPO0pHZEYMd8pu4lWfM9e5csKNcbsPapv-DABL_Er53sBYgFudKtq1mgBgKAB4GX88QdqAep67ECqAenzLECqAeo7bECqAemvhuoB8zOsQKoB_PRG6gHltgbqAeqm7ECqAeOzhuoB5PYG6gH8OAbqAfulrECqAevvrECqAef4bECqAem67ECqAfVyRuoB9m2sQKoB5oGqAf_nrECqAffn7ECqAf4wrECqAf7wrEC2AcB0ggzCIBhEAEYnwMyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOliXh6LAy8mYA2ABsQnHDgVwshNrV4AKAZgLAcgLAaoNAkdCyA0B6g0TCMbmosDLyZgDFaeFywEdJ9cnKIgOCdgTDNAVAcoWAgoA-BYBgBcBshcEGAFQBroXAjgBshgJEgLxaBgCIgEA0BgB6BgBshkBN8IZAggB&gclid=EAIaIQobChMIst-iwMvJmAMVp4XLAR0n1ycoEAEYASAAEgKzSfD_BwE&num=1&cid=CAQSmQIAogo4dWHhEWwycAY0SGtmFntSnKbpnRTA5cOfyIIauqKdkqfUM7lgPSdWojDyMTTKpo3LoPYP3oNQiU32ZpeJT6AxApdR5oJNus4pjHmzNySUNekbq6jjZnQytL3mrgLcmaHb4E-mlkLkR1KiKUln2Adms0gVNjSXYg9ndE4JPJW5cLyOxkX_W3GdQ8b2yZCTQxy6HjtPZ1MjynM6LL5th3kd5hTav1e8MxgUFz9YF6sEWi5RlHKq7ub9x7MsFgTg8PZ0PBJeO88JVVYiqtXz7J3G0hJH0jaL8-R1MjD-bBTGdu0_RDVJAGXUvdxwjlcYBMttCbcEsU6ktbgEiwVfHNHDOlWXbf8aZ72KVDdJBBDaXlxQ9h-sJhgB&sig=AOD64_1z5MQtviHgTmjsDW3R_udy9jcO8Q&rf=2&nb=2&adurl=https://testlibrary.com/iq-test/%3Futm_source%3Dgdn%26utm_medium%3Dcpc%26utm_campaign%3D23981680953%26utm_content%3D200851317311%26gad_source%3D5%26gad_campaignid%3D23981680953
                    - img [ref=f7e7] [cursor=pointer]
                    - button [ref=f7e11] [cursor=pointer]:
                      - img [ref=f7e12]
                  - iframe
            - heading [level=4] [ref=e80]:
              - link [ref=e81]:
                - /url: "#Men"
                - generic [ref=e83]: 
                - text: Men
          - heading [level=4] [ref=e86]:
            - link [ref=e87]:
              - /url: "#Kids"
              - generic [ref=e89]: 
              - text: Kids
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
                    - text: T-Shirts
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
                - paragraph [ref=e172]:
                  - link [ref=e173] [cursor=pointer]:
                    - /url: "#"
                    - img [ref=e174]
                    - text: Sleeveless Dress
                - generic [ref=e176] [cursor=pointer]:
                  - generic [ref=e177]: 
                  - text: Add to cart
              - generic [ref=e178]:
                - heading [level=2] [ref=e179]: Rs. 1000
                - paragraph [ref=e180]: Sleeveless Dress
                - generic [ref=e181] [cursor=pointer]:
                  - generic [ref=e182]: 
                  - text: Add to cart
            - list [ref=e184]:
              - listitem [ref=e185]:
                - link [ref=e186]:
                  - /url: /product_details/3
                  - generic [ref=e187]: 
                  - text: View Product
          - generic [ref=e189]:
            - generic [ref=e190]:
              - generic [ref=e191]:
                - img [ref=e192]
                - heading [level=2] [ref=e193]: Rs. 1500
                - paragraph [ref=e194]:
                  - link [ref=e195] [cursor=pointer]:
                    - /url: "#"
                    - img [ref=e196]
                    - text: Stylish Dress
                - generic [ref=e198] [cursor=pointer]:
                  - generic [ref=e199]: 
                  - text: Add to cart
              - generic [ref=e200]:
                - heading [level=2] [ref=e201]: Rs. 1500
                - paragraph [ref=e202]: Stylish Dress
                - generic [ref=e203] [cursor=pointer]:
                  - generic [ref=e204]: 
                  - text: Add to cart
            - list [ref=e206]:
              - listitem [ref=e207]:
                - link [ref=e208]:
                  - /url: /product_details/4
                  - generic [ref=e209]: 
                  - text: View Product
          - generic [ref=e211]:
            - generic [ref=e212]:
              - generic [ref=e213]:
                - img [ref=e214]
                - heading [level=2] [ref=e215]: Rs. 600
                - paragraph [ref=e216]: Winter Top
                - generic [ref=e217] [cursor=pointer]:
                  - generic [ref=e218]: 
                  - text: Add to cart
              - generic [ref=e219]:
                - heading [level=2] [ref=e220]: Rs. 600
                - paragraph [ref=e221]: Winter Top
                - generic [ref=e222] [cursor=pointer]:
                  - generic [ref=e223]: 
                  - text: Add to cart
            - list [ref=e225]:
              - listitem [ref=e226]:
                - link [ref=e227]:
                  - /url: /product_details/5
                  - generic [ref=e228]: 
                  - text: View Product
          - generic [ref=e230]:
            - generic [ref=e231]:
              - generic [ref=e232]:
                - img [ref=e233]
                - heading [level=2] [ref=e234]: Rs. 400
                - paragraph [ref=e235]: Summer White Top
                - generic [ref=e236] [cursor=pointer]:
                  - generic [ref=e237]: 
                  - text: Add to cart
              - generic [ref=e238]:
                - heading [level=2] [ref=e239]: Rs. 400
                - paragraph [ref=e240]: Summer White Top
                - generic [ref=e241] [cursor=pointer]:
                  - generic [ref=e242]: 
                  - text: Add to cart
            - list [ref=e244]:
              - listitem [ref=e245]:
                - link [ref=e246]:
                  - /url: /product_details/6
                  - generic [ref=e247]: 
                  - text: View Product
          - generic [ref=e249]:
            - generic [ref=e250]:
              - generic [ref=e251]:
                - img [ref=e252]
                - heading [level=2] [ref=e253]: Rs. 1000
                - paragraph [ref=e254]: Madame Top For Women
                - generic [ref=e255] [cursor=pointer]:
                  - generic [ref=e256]: 
                  - text: Add to cart
              - generic [ref=e257]:
                - heading [level=2] [ref=e258]: Rs. 1000
                - paragraph [ref=e259]: Madame Top For Women
                - generic [ref=e260] [cursor=pointer]:
                  - generic [ref=e261]: 
                  - text: Add to cart
            - list [ref=e263]:
              - listitem [ref=e264]:
                - link [ref=e265]:
                  - /url: /product_details/7
                  - generic [ref=e266]: 
                  - text: View Product
          - generic [ref=e268]:
            - generic [ref=e269]:
              - generic [ref=e270]:
                - img [ref=e271]
                - heading [level=2] [ref=e272]: Rs. 700
                - paragraph [ref=e273]: Fancy Green Top
                - generic [ref=e274] [cursor=pointer]:
                  - generic [ref=e275]: 
                  - text: Add to cart
              - generic [ref=e276]:
                - heading [level=2] [ref=e277]: Rs. 700
                - paragraph [ref=e278]: Fancy Green Top
                - generic [ref=e279] [cursor=pointer]:
                  - generic [ref=e280]: 
                  - text: Add to cart
            - list [ref=e282]:
              - listitem [ref=e283]:
                - link [ref=e284]:
                  - /url: /product_details/8
                  - generic [ref=e285]: 
                  - text: View Product
          - generic [ref=e287]:
            - generic [ref=e288]:
              - generic [ref=e289]:
                - img [ref=e290]
                - heading [level=2] [ref=e291]: Rs. 499
                - paragraph [ref=e292]: Sleeves Printed Top - White
                - generic [ref=e293] [cursor=pointer]:
                  - generic [ref=e294]: 
                  - text: Add to cart
              - generic [ref=e295]:
                - heading [level=2] [ref=e296]: Rs. 499
                - paragraph [ref=e297]: Sleeves Printed Top - White
                - generic [ref=e298] [cursor=pointer]:
                  - generic [ref=e299]: 
                  - text: Add to cart
            - list [ref=e301]:
              - listitem [ref=e302]:
                - link [ref=e303]:
                  - /url: /product_details/11
                  - generic [ref=e304]: 
                  - text: View Product
          - generic [ref=e306]:
            - generic [ref=e307]:
              - generic [ref=e308]:
                - img [ref=e309]
                - heading [level=2] [ref=e310]: Rs. 359
                - paragraph [ref=e311]: Half Sleeves Top Schiffli Detailing - Pink
                - generic [ref=e312] [cursor=pointer]:
                  - generic [ref=e313]: 
                  - text: Add to cart
              - generic [ref=e314]:
                - heading [level=2] [ref=e315]: Rs. 359
                - paragraph [ref=e316]: Half Sleeves Top Schiffli Detailing - Pink
                - generic [ref=e317] [cursor=pointer]:
                  - generic [ref=e318]: 
                  - text: Add to cart
            - list [ref=e320]:
              - listitem [ref=e321]:
                - link [ref=e322]:
                  - /url: /product_details/12
                  - generic [ref=e323]: 
                  - text: View Product
          - generic [ref=e325]:
            - generic [ref=e326]:
              - generic [ref=e327]:
                - img [ref=e328]
                - heading [level=2] [ref=e329]: Rs. 278
                - paragraph [ref=e330]: Frozen Tops For Kids
                - generic [ref=e331] [cursor=pointer]:
                  - generic [ref=e332]: 
                  - text: Add to cart
              - generic [ref=e333]:
                - heading [level=2] [ref=e334]: Rs. 278
                - paragraph [ref=e335]: Frozen Tops For Kids
                - generic [ref=e336] [cursor=pointer]:
                  - generic [ref=e337]: 
                  - text: Add to cart
            - list [ref=e339]:
              - listitem [ref=e340]:
                - link [ref=e341]:
                  - /url: /product_details/13
                  - generic [ref=e342]: 
                  - text: View Product
          - generic [ref=e344]:
            - generic [ref=e345]:
              - generic [ref=e346]:
                - img [ref=e347]
                - heading [level=2] [ref=e348]: Rs. 679
                - paragraph [ref=e349]: Full Sleeves Top Cherry - Pink
                - generic [ref=e350] [cursor=pointer]:
                  - generic [ref=e351]: 
                  - text: Add to cart
              - generic [ref=e352]:
                - heading [level=2] [ref=e353]: Rs. 679
                - paragraph [ref=e354]: Full Sleeves Top Cherry - Pink
                - generic [ref=e355] [cursor=pointer]:
                  - generic [ref=e356]: 
                  - text: Add to cart
            - list [ref=e358]:
              - listitem [ref=e359]:
                - link [ref=e360]:
                  - /url: /product_details/14
                  - generic [ref=e361]: 
                  - text: View Product
          - generic [ref=e363]:
            - generic [ref=e364]:
              - generic [ref=e365]:
                - img [ref=e366]
                - heading [level=2] [ref=e367]: Rs. 315
                - paragraph [ref=e368]: Printed Off Shoulder Top - White
                - generic [ref=e369] [cursor=pointer]:
                  - generic [ref=e370]: 
                  - text: Add to cart
              - generic [ref=e371]:
                - heading [level=2] [ref=e372]: Rs. 315
                - paragraph [ref=e373]: Printed Off Shoulder Top - White
                - generic [ref=e374] [cursor=pointer]:
                  - generic [ref=e375]: 
                  - text: Add to cart
            - list [ref=e377]:
              - listitem [ref=e378]:
                - link [ref=e379]:
                  - /url: /product_details/15
                  - generic [ref=e380]: 
                  - text: View Product
          - generic [ref=e382]:
            - generic [ref=e383]:
              - generic [ref=e384]:
                - img [ref=e385]
                - heading [level=2] [ref=e386]: Rs. 478
                - paragraph [ref=e387]: Sleeves Top and Short - Blue & Pink
                - generic [ref=e388] [cursor=pointer]:
                  - generic [ref=e389]: 
                  - text: Add to cart
              - generic [ref=e390]:
                - heading [level=2] [ref=e391]: Rs. 478
                - paragraph [ref=e392]: Sleeves Top and Short - Blue & Pink
                - generic [ref=e393] [cursor=pointer]:
                  - generic [ref=e394]: 
                  - text: Add to cart
            - list [ref=e396]:
              - listitem [ref=e397]:
                - link [ref=e398]:
                  - /url: /product_details/16
                  - generic [ref=e399]: 
                  - text: View Product
          - generic [ref=e401]:
            - generic [ref=e402]:
              - generic [ref=e403]:
                - img [ref=e404]
                - heading [level=2] [ref=e405]: Rs. 1200
                - paragraph [ref=e406]: Little Girls Mr. Panda Shirt
                - generic [ref=e407] [cursor=pointer]:
                  - generic [ref=e408]: 
                  - text: Add to cart
              - generic [ref=e409]:
                - heading [level=2] [ref=e410]: Rs. 1200
                - paragraph [ref=e411]: Little Girls Mr. Panda Shirt
                - generic [ref=e412] [cursor=pointer]:
                  - generic [ref=e413]: 
                  - text: Add to cart
            - list [ref=e415]:
              - listitem [ref=e416]:
                - link [ref=e417]:
                  - /url: /product_details/18
                  - generic [ref=e418]: 
                  - text: View Product
          - generic [ref=e420]:
            - generic [ref=e421]:
              - generic [ref=e422]:
                - img [ref=e423]
                - heading [level=2] [ref=e424]: Rs. 1050
                - paragraph [ref=e425]: Sleeveless Unicorn Patch Gown - Pink
                - generic [ref=e426] [cursor=pointer]:
                  - generic [ref=e427]: 
                  - text: Add to cart
              - generic [ref=e428]:
                - heading [level=2] [ref=e429]: Rs. 1050
                - paragraph [ref=e430]: Sleeveless Unicorn Patch Gown - Pink
                - generic [ref=e431] [cursor=pointer]:
                  - generic [ref=e432]: 
                  - text: Add to cart
            - list [ref=e434]:
              - listitem [ref=e435]:
                - link [ref=e436]:
                  - /url: /product_details/19
                  - generic [ref=e437]: 
                  - text: View Product
          - generic [ref=e439]:
            - generic [ref=e440]:
              - generic [ref=e441]:
                - img [ref=e442]
                - heading [level=2] [ref=e443]: Rs. 1190
                - paragraph [ref=e444]: Cotton Mull Embroidered Dress
                - generic [ref=e445] [cursor=pointer]:
                  - generic [ref=e446]: 
                  - text: Add to cart
              - generic [ref=e447]:
                - heading [level=2] [ref=e448]: Rs. 1190
                - paragraph [ref=e449]: Cotton Mull Embroidered Dress
                - generic [ref=e450] [cursor=pointer]:
                  - generic [ref=e451]: 
                  - text: Add to cart
            - list [ref=e453]:
              - listitem [ref=e454]:
                - link [ref=e455]:
                  - /url: /product_details/20
                  - generic [ref=e456]: 
                  - text: View Product
          - generic [ref=e458]:
            - generic [ref=e459]:
              - generic [ref=e460]:
                - img [ref=e461]
                - heading [level=2] [ref=e462]: Rs. 1530
                - paragraph [ref=e463]: Blue Cotton Indie Mickey Dress
                - generic [ref=e464] [cursor=pointer]:
                  - generic [ref=e465]: 
                  - text: Add to cart
              - generic [ref=e466]:
                - heading [level=2] [ref=e467]: Rs. 1530
                - paragraph [ref=e468]: Blue Cotton Indie Mickey Dress
                - generic [ref=e469] [cursor=pointer]:
                  - generic [ref=e470]: 
                  - text: Add to cart
            - list [ref=e472]:
              - listitem [ref=e473]:
                - link [ref=e474]:
                  - /url: /product_details/21
                  - generic [ref=e475]: 
                  - text: View Product
          - generic [ref=e477]:
            - generic [ref=e478]:
              - generic [ref=e479]:
                - img [ref=e480]
                - heading [level=2] [ref=e481]: Rs. 1600
                - paragraph [ref=e482]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
                - generic [ref=e483] [cursor=pointer]:
                  - generic [ref=e484]: 
                  - text: Add to cart
              - generic [ref=e485]:
                - heading [level=2] [ref=e486]: Rs. 1600
                - paragraph [ref=e487]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
                - generic [ref=e488] [cursor=pointer]:
                  - generic [ref=e489]: 
                  - text: Add to cart
            - list [ref=e491]:
              - listitem [ref=e492]:
                - link [ref=e493]:
                  - /url: /product_details/22
                  - generic [ref=e494]: 
                  - text: View Product
          - generic [ref=e496]:
            - generic [ref=e497]:
              - generic [ref=e498]:
                - img [ref=e499]
                - heading [level=2] [ref=e500]: Rs. 1100
                - paragraph [ref=e501]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
                - generic [ref=e502] [cursor=pointer]:
                  - generic [ref=e503]: 
                  - text: Add to cart
              - generic [ref=e504]:
                - heading [level=2] [ref=e505]: Rs. 1100
                - paragraph [ref=e506]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
                - generic [ref=e507] [cursor=pointer]:
                  - generic [ref=e508]: 
                  - text: Add to cart
            - list [ref=e510]:
              - listitem [ref=e511]:
                - link [ref=e512]:
                  - /url: /product_details/23
                  - generic [ref=e513]: 
                  - text: View Product
          - generic [ref=e515]:
            - generic [ref=e516]:
              - generic [ref=e517]:
                - img [ref=e518]
                - heading [level=2] [ref=e519]: Rs. 849
                - paragraph [ref=e520]: Colour Blocked Shirt – Sky Blue
                - generic [ref=e521] [cursor=pointer]:
                  - generic [ref=e522]: 
                  - text: Add to cart
              - generic [ref=e523]:
                - heading [level=2] [ref=e524]: Rs. 849
                - paragraph [ref=e525]: Colour Blocked Shirt – Sky Blue
                - generic [ref=e526] [cursor=pointer]:
                  - generic [ref=e527]: 
                  - text: Add to cart
            - list [ref=e529]:
              - listitem [ref=e530]:
                - link [ref=e531]:
                  - /url: /product_details/24
                  - generic [ref=e532]: 
                  - text: View Product
          - generic [ref=e534]:
            - generic [ref=e535]:
              - generic [ref=e536]:
                - img [ref=e537]
                - heading [level=2] [ref=e538]: Rs. 1299
                - paragraph [ref=e539]: Pure Cotton V-Neck T-Shirt
                - generic [ref=e540] [cursor=pointer]:
                  - generic [ref=e541]: 
                  - text: Add to cart
              - generic [ref=e542]:
                - heading [level=2] [ref=e543]: Rs. 1299
                - paragraph [ref=e544]: Pure Cotton V-Neck T-Shirt
                - generic [ref=e545] [cursor=pointer]:
                  - generic [ref=e546]: 
                  - text: Add to cart
            - list [ref=e548]:
              - listitem [ref=e549]:
                - link [ref=e550]:
                  - /url: /product_details/28
                  - generic [ref=e551]: 
                  - text: View Product
          - generic [ref=e553]:
            - generic [ref=e554]:
              - generic [ref=e555]:
                - img [ref=e556]
                - heading [level=2] [ref=e557]: Rs. 1000
                - paragraph [ref=e558]: Green Side Placket Detail T-Shirt
                - generic [ref=e559] [cursor=pointer]:
                  - generic [ref=e560]: 
                  - text: Add to cart
              - generic [ref=e561]:
                - heading [level=2] [ref=e562]: Rs. 1000
                - paragraph [ref=e563]: Green Side Placket Detail T-Shirt
                - generic [ref=e564] [cursor=pointer]:
                  - generic [ref=e565]: 
                  - text: Add to cart
            - list [ref=e567]:
              - listitem [ref=e568]:
                - link [ref=e569]:
                  - /url: /product_details/29
                  - generic [ref=e570]: 
                  - text: View Product
          - generic [ref=e572]:
            - generic [ref=e573]:
              - generic [ref=e574]:
                - img [ref=e575]
                - heading [level=2] [ref=e576]: Rs. 1500
                - paragraph [ref=e577]: Premium Polo T-Shirts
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
    - generic [ref=e830]:
      - insertion [ref=e832]
      - paragraph [ref=e836]: Copyright © 2021 All rights reserved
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
> 90 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
  91 |     await products.viewProductButton.click();
  92 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  93 |     await products.addquantityInput.fill('2');
  94 |     await products.viewProductAddToCart.click();
  95 | 
  96 | })
```