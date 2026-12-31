# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Add a product to cart and checkout
- Location: tests/ui/products.spec.ts:56:5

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
        - link [ref=e51] [cursor=pointer]:
          - /url: /test_cases
          - button [ref=e52]: Test Cases
        - link [ref=e53] [cursor=pointer]:
          - /url: /api_list
          - button [ref=e54]: APIs list for practice
      - img [ref=e56]
    - link [ref=e57] [cursor=pointer]:
      - /url: "#slider-carousel"
      - generic [ref=e58]: 
    - link [ref=e59] [cursor=pointer]:
      - /url: "#slider-carousel"
      - generic [ref=e60]: 
  - generic [ref=e63]:
    - generic [ref=e65]:
      - heading [level=2] [ref=e66]: Category
      - generic [ref=e67]:
        - heading [level=4] [ref=e70]:
          - link [ref=e71] [cursor=pointer]:
            - /url: "#Women"
            - generic [ref=e73]: 
            - text: Women
        - heading [level=4] [ref=e76]:
          - link [ref=e77] [cursor=pointer]:
            - /url: "#Men"
            - generic [ref=e79]: 
            - text: Men
        - heading [level=4] [ref=e82]:
          - link [ref=e83] [cursor=pointer]:
            - /url: "#Kids"
            - generic [ref=e85]: 
            - text: Kids
      - insertion [ref=e87]:
        - iframe [ref=e89]:
          - iframe [ref=f7e1]:
            - generic [ref=f12e2]:
              - iframe [ref=f12e3] [cursor=pointer]:
                - img [ref=f20e1]
              - link [ref=f12e4] [cursor=pointer]:
                - /url: https://insight.adsrvr.org/track/clk?imp=8f2be420-d4fb-4c5a-a30f-3794bb4d1bde&ag=m2fsfav&sfe=1d6dc4d9&sig=m15dGe27mKeuKZv8qqqMjSKvjq5DtvWXRVFGc1OpOOQ.&crid=h8y77ppz&cf=10714739&fq=0&t=1&td_s=www.automationexercise.com&rcats=&mste=&mfld=3&mssi=&mfsi=&sv=google&uhow=103&agsa=&wp=azZE2QAHEy8By7NXAAddHVXNUmScv_x-jLLyFA&rgz=&dt=PC&osf=Windows&os=Windows10&br=Firefox&svpid=pub-1677597403311019&rlangs=en&mlang=&did=&rcxt=Other&tmpc=-3.17999999999995&vrtd=&osi=&osv=&daid=&dnr=0&vpb=&crrelr=&npt=&cc=3~KLUv_WPYfRZo8gGNCwCEDSDkK4_71FpMEaMPN5S7TRveQgdtMmZzZmF2SJa02A1Q8_yNBVoIaDh5NzdwcHpgx86IHGc0MJjV8eWIv2YYIHdycjZzZTTQArSKiwMJ-omJ0PM_MG5FdVNuSkxwaXN3MV9qNXFaZGhLbUEjHRDywUb0BaMpyeweFYLbf0pXWE8RpeTFEDdVgZqH_MaMrjEYGo2VjZWDART4Dq-E9bimnZ7WCM6XGwWoEzzIEzzQEwD9E3sUjj-AFAGgFACwFAC4FADIFADqFPAUkQGyFQDYFQCAFgGqFgJlbi_8EECGldUVdQcL2JAtWV2BgrMFbP1XXUEAQn6vUSiFVuQfNRHuI1IYi_wzTe0BLa_oICmIS11DtCWnM0XntS4lxk8JX_qxQ-r1x6EhIgTN9rjgeNwOF7n9mYkO7da-Hvlq-ktPCYhGFYOcZIlPt-g33ss2vwbYbS-adELBU-aOq_IUGvlSU-fpCmWJ9mRHVxWLRdmWhgU.&dur=2~KLUv_SMNLtZUkJUAAChNHdmuQwI8wtUdzWEDAi8AAg..&durs=3iz8_C&bdc=131&fpa=455&pcm=3&ict=Unknown&said=nEuSnJLpisw1_j5qZdhKmA&auct=1&tail=1&r=https://adclick.g.doubleclick.net/aclk%3Fsa%3DL%26ai%3DCnXHR2UQ2a6-mHNfmrr4PnbqdsA--p-f2dPb-j45XwI23ARABIP20npUBYLsGyAEJqAMByAMCqgT1AU_QEGHbbiWSmqrgmDlEWBGUojn1NKVPFWWCN2Ek1sa0TAEtkxawM7oq2plJJTUfUd0FywXu66b4jCmd0eR1BIecbZB-0lsQS5JQah1cIgjVW41IS6EO9sZRHl6XrqQ3OH9iZNfuk7grSe1A0hK7CT8OK5HD2ZjYMP7neI1wnRJRNXh8Kju8xjbM_W3uS6fFYYfeCWJyR4YgcJLAJK35uDhvXZuuWE3UESVSOsN_RBDmUXej7MB9jcfllWoLcE-0FFHjs32FJMwFexinFYUIEzMvrFKFgNv7ig28Y1t8Gs6VRtbAL_plEf_6EKD8dP7FIWGYeu-YgAbkqOfmqorOiTOgBiGoB5PYsQKoB5TYsQKoB5XYsQKoB6nrsQKoB6a-G6gHltgbqAeqm7ECqAf_nrECqAffn7ECqAetvrECqAe_07EC2AcA0ggwCIBhEAEyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOlj0mLygzf2YA2AA-gsCCAGADAGqDQJHQuoNEwje-7ygzf2YAxVXs8sBHR1dB_aIDgnQFQGAFwGyFwQYDFAB%26num%3D1%26sig%3DAOD64_3rdl3UqdzZTsphZVrZjuZRzYYuSQ%26adurl%3Dhttps://netshort.onelink.me/XC68?pid=thetradedesk_int&af_siteid=www.automationexercise.com&c=wrr6se4&af_c_id=wrr6se4&af_adset_id=m2fsfav&af_ad_id=h8y77ppz&af_click_lookback=7d&clickid=8f2be420-d4fb-4c5a-a30f-3794bb4d1bde&idfa=&advertising_id=&android_id=&af_sig=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ0aGV0cmFkZWRlc2tfaW50IiwiYXVkIjpbImNsaWNrIl0sInZlciI6InYxIiwiaWF0IjoxNzk4NzE4NjgxLCJleHAiOjE3OTg3MjIyODEsImp0aSI6IjhmMmJlNDIwLWQ0ZmItNGM1YS1hMzBmLTM3OTRiYjRkMWJkZSIsInN1YiI6IlhDNjgiLCJwYXJhbXMiOnsicGlkIjoidGhldHJhZGVkZXNrX2ludCIsImMiOiJ3cnI2c2U0IiwiYWZfc2l0ZWlkIjoid3d3LmF1dG9tYXRpb25leGVyY2lzZS5jb20ifX0.leibTs3wy9ll77H8zlcQd0tZ2lz8gh_pzm6n2w8EFgE
                - img [ref=f12e5]
      - generic [ref=e90]:
        - heading [level=2] [ref=e91]: Brands
        - list [ref=e93]:
          - listitem [ref=e94]:
            - link [ref=e95] [cursor=pointer]:
              - /url: /brand_products/Polo
              - generic [ref=e96]: (6)
              - text: Polo
          - listitem [ref=e97]:
            - link [ref=e98] [cursor=pointer]:
              - /url: /brand_products/H&M
              - generic [ref=e99]: (5)
              - text: H&M
          - listitem [ref=e100]:
            - link [ref=e101] [cursor=pointer]:
              - /url: /brand_products/Madame
              - generic [ref=e102]: (5)
              - text: Madame
          - listitem [ref=e103]:
            - link [ref=e104] [cursor=pointer]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e105]: (3)
              - text: Mast & Harbour
          - listitem [ref=e106]:
            - link [ref=e107] [cursor=pointer]:
              - /url: /brand_products/Babyhug
              - generic [ref=e108]: (4)
              - text: Babyhug
          - listitem [ref=e109]:
            - link [ref=e110] [cursor=pointer]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e111]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e112]:
            - link [ref=e113] [cursor=pointer]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e114]: (3)
              - text: Kookie Kids
          - listitem [ref=e115]:
            - link [ref=e116] [cursor=pointer]:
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
              - paragraph [ref=e127]:
                - link [ref=e128] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e129]
                  - text: Blue Top
              - generic [ref=e131] [cursor=pointer]:
                - generic [ref=e132]: 
                - text: Add to cart
            - generic [ref=e133]:
              - heading [level=2] [ref=e134]: Rs. 500
              - paragraph [ref=e135]: Blue Top
              - generic [ref=e136] [cursor=pointer]:
                - generic [ref=e137]: 
                - text: Add to cart
          - list [ref=e139]:
            - listitem [ref=e140]:
              - link [ref=e141] [cursor=pointer]:
                - /url: /product_details/1
                - generic [ref=e142]: 
                - text: View Product
        - generic [ref=e144]:
          - generic [ref=e145]:
            - generic [ref=e146]:
              - img [ref=e147]
              - heading [level=2] [ref=e148]: Rs. 400
              - paragraph [ref=e149]:
                - link [ref=e150] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e151]
                  - text: Men Tshirt
                - link [ref=e153] [cursor=pointer]:
                  - img [ref=e155]
                  - text: T-Shirt e-commerce
              - generic [ref=e157] [cursor=pointer]:
                - generic [ref=e158]: 
                - text: Add to cart
            - generic [ref=e159]:
              - heading [level=2] [ref=e160]: Rs. 400
              - paragraph [ref=e161]: Men Tshirt
              - generic [ref=e162] [cursor=pointer]:
                - generic [ref=e163]: 
                - text: Add to cart
          - list [ref=e165]:
            - listitem [ref=e166]:
              - link [ref=e167] [cursor=pointer]:
                - /url: /product_details/2
                - generic [ref=e168]: 
                - text: View Product
        - generic [ref=e170]:
          - generic [ref=e171]:
            - generic [ref=e172]:
              - img [ref=e173]
              - heading [level=2] [ref=e174]: Rs. 1000
              - paragraph [ref=e175]:
                - link [ref=e176] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e177]
                  - text: Sleeveless Dress
              - generic [ref=e179] [cursor=pointer]:
                - generic [ref=e180]: 
                - text: Add to cart
            - generic [ref=e181]:
              - heading [level=2] [ref=e182]: Rs. 1000
              - paragraph [ref=e183]: Sleeveless Dress
              - generic [ref=e184] [cursor=pointer]:
                - generic [ref=e185]: 
                - text: Add to cart
          - list [ref=e187]:
            - listitem [ref=e188]:
              - link [ref=e189] [cursor=pointer]:
                - /url: /product_details/3
                - generic [ref=e190]: 
                - text: View Product
        - generic [ref=e192]:
          - generic [ref=e193]:
            - generic [ref=e194]:
              - img [ref=e195]
              - heading [level=2] [ref=e196]: Rs. 1500
              - paragraph [ref=e197]:
                - text: Stylish Dress
                - link [ref=e198] [cursor=pointer]:
                  - img [ref=e200]
                  - text: Dress e-commerce
              - generic [ref=e202] [cursor=pointer]:
                - generic [ref=e203]: 
                - text: Add to cart
            - generic [ref=e204]:
              - heading [level=2] [ref=e205]: Rs. 1500
              - paragraph [ref=e206]: Stylish Dress
              - generic [ref=e207] [cursor=pointer]:
                - generic [ref=e208]: 
                - text: Add to cart
          - list [ref=e210]:
            - listitem [ref=e211]:
              - link [ref=e212] [cursor=pointer]:
                - /url: /product_details/4
                - generic [ref=e213]: 
                - text: View Product
        - generic [ref=e215]:
          - generic [ref=e216]:
            - generic [ref=e217]:
              - img [ref=e218]
              - heading [level=2] [ref=e219]: Rs. 600
              - paragraph [ref=e220]: Winter Top
              - generic [ref=e221] [cursor=pointer]:
                - generic [ref=e222]: 
                - text: Add to cart
            - generic [ref=e223]:
              - heading [level=2] [ref=e224]: Rs. 600
              - paragraph [ref=e225]: Winter Top
              - generic [ref=e226] [cursor=pointer]:
                - generic [ref=e227]: 
                - text: Add to cart
          - list [ref=e229]:
            - listitem [ref=e230]:
              - link [ref=e231] [cursor=pointer]:
                - /url: /product_details/5
                - generic [ref=e232]: 
                - text: View Product
        - generic [ref=e234]:
          - generic [ref=e235]:
            - generic [ref=e236]:
              - img [ref=e237]
              - heading [level=2] [ref=e238]: Rs. 400
              - paragraph [ref=e239]: Summer White Top
              - generic [ref=e240] [cursor=pointer]:
                - generic [ref=e241]: 
                - text: Add to cart
            - generic [ref=e242]:
              - heading [level=2] [ref=e243]: Rs. 400
              - paragraph [ref=e244]: Summer White Top
              - generic [ref=e245] [cursor=pointer]:
                - generic [ref=e246]: 
                - text: Add to cart
          - list [ref=e248]:
            - listitem [ref=e249]:
              - link [ref=e250] [cursor=pointer]:
                - /url: /product_details/6
                - generic [ref=e251]: 
                - text: View Product
        - generic [ref=e253]:
          - generic [ref=e254]:
            - generic [ref=e255]:
              - img [ref=e256]
              - heading [level=2] [ref=e257]: Rs. 1000
              - paragraph [ref=e258]: Madame Top For Women
              - generic [ref=e259] [cursor=pointer]:
                - generic [ref=e260]: 
                - text: Add to cart
            - generic [ref=e261]:
              - heading [level=2] [ref=e262]: Rs. 1000
              - paragraph [ref=e263]: Madame Top For Women
              - generic [ref=e264] [cursor=pointer]:
                - generic [ref=e265]: 
                - text: Add to cart
          - list [ref=e267]:
            - listitem [ref=e268]:
              - link [ref=e269] [cursor=pointer]:
                - /url: /product_details/7
                - generic [ref=e270]: 
                - text: View Product
        - generic [ref=e272]:
          - generic [ref=e273]:
            - generic [ref=e274]:
              - img [ref=e275]
              - heading [level=2] [ref=e276]: Rs. 700
              - paragraph [ref=e277]: Fancy Green Top
              - generic [ref=e278] [cursor=pointer]:
                - generic [ref=e279]: 
                - text: Add to cart
            - generic [ref=e280]:
              - heading [level=2] [ref=e281]: Rs. 700
              - paragraph [ref=e282]: Fancy Green Top
              - generic [ref=e283] [cursor=pointer]:
                - generic [ref=e284]: 
                - text: Add to cart
          - list [ref=e286]:
            - listitem [ref=e287]:
              - link [ref=e288] [cursor=pointer]:
                - /url: /product_details/8
                - generic [ref=e289]: 
                - text: View Product
        - generic [ref=e291]:
          - generic [ref=e292]:
            - generic [ref=e293]:
              - img [ref=e294]
              - heading [level=2] [ref=e295]: Rs. 499
              - paragraph [ref=e296]: Sleeves Printed Top - White
              - generic [ref=e297] [cursor=pointer]:
                - generic [ref=e298]: 
                - text: Add to cart
            - generic [ref=e299]:
              - heading [level=2] [ref=e300]: Rs. 499
              - paragraph [ref=e301]: Sleeves Printed Top - White
              - generic [ref=e302] [cursor=pointer]:
                - generic [ref=e303]: 
                - text: Add to cart
          - list [ref=e305]:
            - listitem [ref=e306]:
              - link [ref=e307] [cursor=pointer]:
                - /url: /product_details/11
                - generic [ref=e308]: 
                - text: View Product
        - generic [ref=e310]:
          - generic [ref=e311]:
            - generic [ref=e312]:
              - img [ref=e313]
              - heading [level=2] [ref=e314]: Rs. 359
              - paragraph [ref=e315]:
                - text: Half Sleeves Top Schiffli Detailing - Pink
                - link [ref=e316] [cursor=pointer]:
                  - img [ref=e318]
                  - text: Sleeveless tops
              - generic [ref=e320] [cursor=pointer]:
                - generic [ref=e321]: 
                - text: Add to cart
            - generic [ref=e322]:
              - heading [level=2] [ref=e323]: Rs. 359
              - paragraph [ref=e324]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e325] [cursor=pointer]:
                - generic [ref=e326]: 
                - text: Add to cart
          - list [ref=e328]:
            - listitem [ref=e329]:
              - link [ref=e330] [cursor=pointer]:
                - /url: /product_details/12
                - generic [ref=e331]: 
                - text: View Product
        - generic [ref=e333]:
          - generic [ref=e334]:
            - generic [ref=e335]:
              - img [ref=e336]
              - heading [level=2] [ref=e337]: Rs. 278
              - paragraph [ref=e338]: Frozen Tops For Kids
              - generic [ref=e339] [cursor=pointer]:
                - generic [ref=e340]: 
                - text: Add to cart
            - generic [ref=e341]:
              - heading [level=2] [ref=e342]: Rs. 278
              - paragraph [ref=e343]: Frozen Tops For Kids
              - generic [ref=e344] [cursor=pointer]:
                - generic [ref=e345]: 
                - text: Add to cart
          - list [ref=e347]:
            - listitem [ref=e348]:
              - link [ref=e349] [cursor=pointer]:
                - /url: /product_details/13
                - generic [ref=e350]: 
                - text: View Product
        - generic [ref=e352]:
          - generic [ref=e353]:
            - generic [ref=e354]:
              - img [ref=e355]
              - heading [level=2] [ref=e356]: Rs. 679
              - paragraph [ref=e357]: Full Sleeves Top Cherry - Pink
              - generic [ref=e358] [cursor=pointer]:
                - generic [ref=e359]: 
                - text: Add to cart
            - generic [ref=e360]:
              - heading [level=2] [ref=e361]: Rs. 679
              - paragraph [ref=e362]: Full Sleeves Top Cherry - Pink
              - generic [ref=e363] [cursor=pointer]:
                - generic [ref=e364]: 
                - text: Add to cart
          - list [ref=e366]:
            - listitem [ref=e367]:
              - link [ref=e368] [cursor=pointer]:
                - /url: /product_details/14
                - generic [ref=e369]: 
                - text: View Product
        - generic [ref=e371]:
          - generic [ref=e372]:
            - generic [ref=e373]:
              - img [ref=e374]
              - heading [level=2] [ref=e375]: Rs. 315
              - paragraph [ref=e376]: Printed Off Shoulder Top - White
              - generic [ref=e377] [cursor=pointer]:
                - generic [ref=e378]: 
                - text: Add to cart
            - generic [ref=e379]:
              - heading [level=2] [ref=e380]: Rs. 315
              - paragraph [ref=e381]: Printed Off Shoulder Top - White
              - generic [ref=e382] [cursor=pointer]:
                - generic [ref=e383]: 
                - text: Add to cart
          - list [ref=e385]:
            - listitem [ref=e386]:
              - link [ref=e387] [cursor=pointer]:
                - /url: /product_details/15
                - generic [ref=e388]: 
                - text: View Product
        - generic [ref=e390]:
          - generic [ref=e391]:
            - generic [ref=e392]:
              - img [ref=e393]
              - heading [level=2] [ref=e394]: Rs. 478
              - paragraph [ref=e395]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e396] [cursor=pointer]:
                - generic [ref=e397]: 
                - text: Add to cart
            - generic [ref=e398]:
              - heading [level=2] [ref=e399]: Rs. 478
              - paragraph [ref=e400]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e401] [cursor=pointer]:
                - generic [ref=e402]: 
                - text: Add to cart
          - list [ref=e404]:
            - listitem [ref=e405]:
              - link [ref=e406] [cursor=pointer]:
                - /url: /product_details/16
                - generic [ref=e407]: 
                - text: View Product
        - generic [ref=e409]:
          - generic [ref=e410]:
            - generic [ref=e411]:
              - img [ref=e412]
              - heading [level=2] [ref=e413]: Rs. 1200
              - paragraph [ref=e414]: Little Girls Mr. Panda Shirt
              - generic [ref=e415] [cursor=pointer]:
                - generic [ref=e416]: 
                - text: Add to cart
            - generic [ref=e417]:
              - heading [level=2] [ref=e418]: Rs. 1200
              - paragraph [ref=e419]: Little Girls Mr. Panda Shirt
              - generic [ref=e420] [cursor=pointer]:
                - generic [ref=e421]: 
                - text: Add to cart
          - list [ref=e423]:
            - listitem [ref=e424]:
              - link [ref=e425] [cursor=pointer]:
                - /url: /product_details/18
                - generic [ref=e426]: 
                - text: View Product
        - generic [ref=e428]:
          - generic [ref=e429]:
            - generic [ref=e430]:
              - img [ref=e431]
              - heading [level=2] [ref=e432]: Rs. 1050
              - paragraph [ref=e433]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e434] [cursor=pointer]:
                - generic [ref=e435]: 
                - text: Add to cart
            - generic [ref=e436]:
              - heading [level=2] [ref=e437]: Rs. 1050
              - paragraph [ref=e438]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e439] [cursor=pointer]:
                - generic [ref=e440]: 
                - text: Add to cart
          - list [ref=e442]:
            - listitem [ref=e443]:
              - link [ref=e444] [cursor=pointer]:
                - /url: /product_details/19
                - generic [ref=e445]: 
                - text: View Product
        - generic [ref=e447]:
          - generic [ref=e448]:
            - generic [ref=e449]:
              - img [ref=e450]
              - heading [level=2] [ref=e451]: Rs. 1190
              - paragraph [ref=e452]: Cotton Mull Embroidered Dress
              - generic [ref=e453] [cursor=pointer]:
                - generic [ref=e454]: 
                - text: Add to cart
            - generic [ref=e455]:
              - heading [level=2] [ref=e456]: Rs. 1190
              - paragraph [ref=e457]: Cotton Mull Embroidered Dress
              - generic [ref=e458] [cursor=pointer]:
                - generic [ref=e459]: 
                - text: Add to cart
          - list [ref=e461]:
            - listitem [ref=e462]:
              - link [ref=e463] [cursor=pointer]:
                - /url: /product_details/20
                - generic [ref=e464]: 
                - text: View Product
        - generic [ref=e466]:
          - generic [ref=e467]:
            - generic [ref=e468]:
              - img [ref=e469]
              - heading [level=2] [ref=e470]: Rs. 1530
              - paragraph [ref=e471]: Blue Cotton Indie Mickey Dress
              - generic [ref=e472] [cursor=pointer]:
                - generic [ref=e473]: 
                - text: Add to cart
            - generic [ref=e474]:
              - heading [level=2] [ref=e475]: Rs. 1530
              - paragraph [ref=e476]: Blue Cotton Indie Mickey Dress
              - generic [ref=e477] [cursor=pointer]:
                - generic [ref=e478]: 
                - text: Add to cart
          - list [ref=e480]:
            - listitem [ref=e481]:
              - link [ref=e482] [cursor=pointer]:
                - /url: /product_details/21
                - generic [ref=e483]: 
                - text: View Product
        - generic [ref=e485]:
          - generic [ref=e486]:
            - generic [ref=e487]:
              - img [ref=e488]
              - heading [level=2] [ref=e489]: Rs. 1600
              - paragraph [ref=e490]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e491] [cursor=pointer]:
                - generic [ref=e492]: 
                - text: Add to cart
            - generic [ref=e493]:
              - heading [level=2] [ref=e494]: Rs. 1600
              - paragraph [ref=e495]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e496] [cursor=pointer]:
                - generic [ref=e497]: 
                - text: Add to cart
          - list [ref=e499]:
            - listitem [ref=e500]:
              - link [ref=e501] [cursor=pointer]:
                - /url: /product_details/22
                - generic [ref=e502]: 
                - text: View Product
        - generic [ref=e504]:
          - generic [ref=e505]:
            - generic [ref=e506]:
              - img [ref=e507]
              - heading [level=2] [ref=e508]: Rs. 1100
              - paragraph [ref=e509]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e510] [cursor=pointer]:
                - generic [ref=e511]: 
                - text: Add to cart
            - generic [ref=e512]:
              - heading [level=2] [ref=e513]: Rs. 1100
              - paragraph [ref=e514]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e515] [cursor=pointer]:
                - generic [ref=e516]: 
                - text: Add to cart
          - list [ref=e518]:
            - listitem [ref=e519]:
              - link [ref=e520] [cursor=pointer]:
                - /url: /product_details/23
                - generic [ref=e521]: 
                - text: View Product
        - generic [ref=e523]:
          - generic [ref=e524]:
            - generic [ref=e525]:
              - img [ref=e526]
              - heading [level=2] [ref=e527]: Rs. 849
              - paragraph [ref=e528]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e529] [cursor=pointer]:
                - generic [ref=e530]: 
                - text: Add to cart
            - generic [ref=e531]:
              - heading [level=2] [ref=e532]: Rs. 849
              - paragraph [ref=e533]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e534] [cursor=pointer]:
                - generic [ref=e535]: 
                - text: Add to cart
          - list [ref=e537]:
            - listitem [ref=e538]:
              - link [ref=e539] [cursor=pointer]:
                - /url: /product_details/24
                - generic [ref=e540]: 
                - text: View Product
        - generic [ref=e542]:
          - generic [ref=e543]:
            - generic [ref=e544]:
              - img [ref=e545]
              - heading [level=2] [ref=e546]: Rs. 1299
              - paragraph [ref=e547]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e548] [cursor=pointer]:
                - generic [ref=e549]: 
                - text: Add to cart
            - generic [ref=e550]:
              - heading [level=2] [ref=e551]: Rs. 1299
              - paragraph [ref=e552]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e553] [cursor=pointer]:
                - generic [ref=e554]: 
                - text: Add to cart
          - list [ref=e556]:
            - listitem [ref=e557]:
              - link [ref=e558] [cursor=pointer]:
                - /url: /product_details/28
                - generic [ref=e559]: 
                - text: View Product
        - generic [ref=e561]:
          - generic [ref=e562]:
            - generic [ref=e563]:
              - img [ref=e564]
              - heading [level=2] [ref=e565]: Rs. 1000
              - paragraph [ref=e566]: Green Side Placket Detail T-Shirt
              - generic [ref=e567] [cursor=pointer]:
                - generic [ref=e568]: 
                - text: Add to cart
            - generic [ref=e569]:
              - heading [level=2] [ref=e570]: Rs. 1000
              - paragraph [ref=e571]: Green Side Placket Detail T-Shirt
              - generic [ref=e572] [cursor=pointer]:
                - generic [ref=e573]: 
                - text: Add to cart
          - list [ref=e575]:
            - listitem [ref=e576]:
              - link [ref=e577] [cursor=pointer]:
                - /url: /product_details/29
                - generic [ref=e578]: 
                - text: View Product
        - generic [ref=e580]:
          - generic [ref=e581]:
            - generic [ref=e582]:
              - img [ref=e583]
              - heading [level=2] [ref=e584]: Rs. 1500
              - paragraph [ref=e585]: Premium Polo T-Shirts
              - generic [ref=e586] [cursor=pointer]:
                - generic [ref=e587]: 
                - text: Add to cart
            - generic [ref=e588]:
              - heading [level=2] [ref=e589]: Rs. 1500
              - paragraph [ref=e590]: Premium Polo T-Shirts
              - generic [ref=e591] [cursor=pointer]:
                - generic [ref=e592]: 
                - text: Add to cart
          - list [ref=e594]:
            - listitem [ref=e595]:
              - link [ref=e596] [cursor=pointer]:
                - /url: /product_details/30
                - generic [ref=e597]: 
                - text: View Product
        - generic [ref=e599]:
          - generic [ref=e600]:
            - generic [ref=e601]:
              - img [ref=e602]
              - heading [level=2] [ref=e603]: Rs. 850
              - paragraph [ref=e604]: Pure Cotton Neon Green Tshirt
              - generic [ref=e605] [cursor=pointer]:
                - generic [ref=e606]: 
                - text: Add to cart
            - generic [ref=e607]:
              - heading [level=2] [ref=e608]: Rs. 850
              - paragraph [ref=e609]: Pure Cotton Neon Green Tshirt
              - generic [ref=e610] [cursor=pointer]:
                - generic [ref=e611]: 
                - text: Add to cart
          - list [ref=e613]:
            - listitem [ref=e614]:
              - link [ref=e615] [cursor=pointer]:
                - /url: /product_details/31
                - generic [ref=e616]: 
                - text: View Product
        - generic [ref=e618]:
          - generic [ref=e619]:
            - generic [ref=e620]:
              - img [ref=e621]
              - heading [level=2] [ref=e622]: Rs. 799
              - paragraph [ref=e623]: Soft Stretch Jeans
              - generic [ref=e624] [cursor=pointer]:
                - generic [ref=e625]: 
                - text: Add to cart
            - generic [ref=e626]:
              - heading [level=2] [ref=e627]: Rs. 799
              - paragraph [ref=e628]: Soft Stretch Jeans
              - generic [ref=e629] [cursor=pointer]:
                - generic [ref=e630]: 
                - text: Add to cart
          - list [ref=e632]:
            - listitem [ref=e633]:
              - link [ref=e634] [cursor=pointer]:
                - /url: /product_details/33
                - generic [ref=e635]: 
                - text: View Product
        - generic [ref=e637]:
          - generic [ref=e638]:
            - generic [ref=e639]:
              - img [ref=e640]
              - heading [level=2] [ref=e641]: Rs. 1200
              - paragraph [ref=e642]: Regular Fit Straight Jeans
              - generic [ref=e643] [cursor=pointer]:
                - generic [ref=e644]: 
                - text: Add to cart
            - generic [ref=e645]:
              - heading [level=2] [ref=e646]: Rs. 1200
              - paragraph [ref=e647]: Regular Fit Straight Jeans
              - generic [ref=e648] [cursor=pointer]:
                - generic [ref=e649]: 
                - text: Add to cart
          - list [ref=e651]:
            - listitem [ref=e652]:
              - link [ref=e653] [cursor=pointer]:
                - /url: /product_details/35
                - generic [ref=e654]: 
                - text: View Product
        - generic [ref=e656]:
          - generic [ref=e657]:
            - generic [ref=e658]:
              - img [ref=e659]
              - heading [level=2] [ref=e660]: Rs. 1400
              - paragraph [ref=e661]: Grunt Blue Slim Fit Jeans
              - generic [ref=e662] [cursor=pointer]:
                - generic [ref=e663]: 
                - text: Add to cart
            - generic [ref=e664]:
              - heading [level=2] [ref=e665]: Rs. 1400
              - paragraph [ref=e666]: Grunt Blue Slim Fit Jeans
              - generic [ref=e667] [cursor=pointer]:
                - generic [ref=e668]: 
                - text: Add to cart
          - list [ref=e670]:
            - listitem [ref=e671]:
              - link [ref=e672] [cursor=pointer]:
                - /url: /product_details/37
                - generic [ref=e673]: 
                - text: View Product
        - generic [ref=e675]:
          - generic [ref=e676]:
            - generic [ref=e677]:
              - img [ref=e678]
              - heading [level=2] [ref=e679]: Rs. 2300
              - paragraph [ref=e680]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e681] [cursor=pointer]:
                - generic [ref=e682]: 
                - text: Add to cart
            - generic [ref=e683]:
              - heading [level=2] [ref=e684]: Rs. 2300
              - paragraph [ref=e685]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e686] [cursor=pointer]:
                - generic [ref=e687]: 
                - text: Add to cart
          - list [ref=e689]:
            - listitem [ref=e690]:
              - link [ref=e691] [cursor=pointer]:
                - /url: /product_details/38
                - generic [ref=e692]: 
                - text: View Product
        - generic [ref=e694]:
          - generic [ref=e695]:
            - generic [ref=e696]:
              - img [ref=e697]
              - heading [level=2] [ref=e698]: Rs. 3000
              - paragraph [ref=e699]: Cotton Silk Hand Block Print Saree
              - generic [ref=e700] [cursor=pointer]:
                - generic [ref=e701]: 
                - text: Add to cart
            - generic [ref=e702]:
              - heading [level=2] [ref=e703]: Rs. 3000
              - paragraph [ref=e704]: Cotton Silk Hand Block Print Saree
              - generic [ref=e705] [cursor=pointer]:
                - generic [ref=e706]: 
                - text: Add to cart
          - list [ref=e708]:
            - listitem [ref=e709]:
              - link [ref=e710] [cursor=pointer]:
                - /url: /product_details/39
                - generic [ref=e711]: 
                - text: View Product
        - generic [ref=e713]:
          - generic [ref=e714]:
            - generic [ref=e715]:
              - img [ref=e716]
              - heading [level=2] [ref=e717]: Rs. 3500
              - paragraph [ref=e718]: Rust Red Linen Saree
              - generic [ref=e719] [cursor=pointer]:
                - generic [ref=e720]: 
                - text: Add to cart
            - generic [ref=e721]:
              - heading [level=2] [ref=e722]: Rs. 3500
              - paragraph [ref=e723]: Rust Red Linen Saree
              - generic [ref=e724] [cursor=pointer]:
                - generic [ref=e725]: 
                - text: Add to cart
          - list [ref=e727]:
            - listitem [ref=e728]:
              - link [ref=e729] [cursor=pointer]:
                - /url: /product_details/40
                - generic [ref=e730]: 
                - text: View Product
        - generic [ref=e732]:
          - generic [ref=e733]:
            - generic [ref=e734]:
              - img [ref=e735]
              - heading [level=2] [ref=e736]: Rs. 5000
              - paragraph [ref=e737]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e738] [cursor=pointer]:
                - generic [ref=e739]: 
                - text: Add to cart
            - generic [ref=e740]:
              - heading [level=2] [ref=e741]: Rs. 5000
              - paragraph [ref=e742]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e743] [cursor=pointer]:
                - generic [ref=e744]: 
                - text: Add to cart
          - list [ref=e746]:
            - listitem [ref=e747]:
              - link [ref=e748] [cursor=pointer]:
                - /url: /product_details/41
                - generic [ref=e749]: 
                - text: View Product
        - generic [ref=e751]:
          - generic [ref=e752]:
            - generic [ref=e753]:
              - img [ref=e754]
              - heading [level=2] [ref=e755]: Rs. 1400
              - paragraph [ref=e756]: Lace Top For Women
              - generic [ref=e757] [cursor=pointer]:
                - generic [ref=e758]: 
                - text: Add to cart
            - generic [ref=e759]:
              - heading [level=2] [ref=e760]: Rs. 1400
              - paragraph [ref=e761]: Lace Top For Women
              - generic [ref=e762] [cursor=pointer]:
                - generic [ref=e763]: 
                - text: Add to cart
          - list [ref=e765]:
            - listitem [ref=e766]:
              - link [ref=e767] [cursor=pointer]:
                - /url: /product_details/42
                - generic [ref=e768]: 
                - text: View Product
        - generic [ref=e770]:
          - generic [ref=e771]:
            - generic [ref=e772]:
              - img [ref=e773]
              - heading [level=2] [ref=e774]: Rs. 1389
              - paragraph [ref=e775]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e776] [cursor=pointer]:
                - generic [ref=e777]: 
                - text: Add to cart
            - generic [ref=e778]:
              - heading [level=2] [ref=e779]: Rs. 1389
              - paragraph [ref=e780]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e781] [cursor=pointer]:
                - generic [ref=e782]: 
                - text: Add to cart
          - list [ref=e784]:
            - listitem [ref=e785]:
              - link [ref=e786] [cursor=pointer]:
                - /url: /product_details/43
                - generic [ref=e787]: 
                - text: View Product
      - generic [ref=e788]:
        - heading [level=2] [ref=e789]: recommended items
        - generic [ref=e790]:
          - generic [ref=e791]:
            - generic [ref=e795]:
              - img [ref=e796]
              - heading [level=2] [ref=e797]: Rs. 500
              - paragraph [ref=e798]: Blue Top
              - generic [ref=e799] [cursor=pointer]:
                - generic [ref=e800]: 
                - text: Add to cart
            - generic [ref=e804]:
              - img [ref=e805]
              - heading [level=2] [ref=e806]: Rs. 400
              - paragraph [ref=e807]: Men Tshirt
              - generic [ref=e808] [cursor=pointer]:
                - generic [ref=e809]: 
                - text: Add to cart
            - generic [ref=e813]:
              - img [ref=e814]
              - heading [level=2] [ref=e815]: Rs. 1000
              - paragraph [ref=e816]: Rs. 1000
              - generic [ref=e817] [cursor=pointer]:
                - generic [ref=e818]: 
                - text: Add to cart
            - text:   
          - link [ref=e819] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e820]: 
          - link [ref=e821] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e822]: 
  - contentinfo [ref=e823]:
    - generic [ref=e828]:
      - heading [level=2] [ref=e829]: Subscription
      - generic [ref=e830]:
        - textbox [ref=e831]:
          - /placeholder: Your email address
        - button [ref=e832] [cursor=pointer]:
          - generic [ref=e833]: 
        - paragraph [ref=e834]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e838]: Copyright © 2021 All rights reserved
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
> 62 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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